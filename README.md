# GCP + k3s Ağ Laboratuvarı

Bu repo, GCP üzerinde kurduğum k3s kümesinin ağ katmanlarını **yaparak ve gözleyerek** incelediğim laboratuvarın notlarını içerir. Her bölümde komut, gerçek çıktı ve "gördüğüm" cümlesi var.

**Ortam:** GCP `europe-west4-a`, `k3s-vpc` (10.10.0.0/24), 3 VM (`k3s-server` 10.10.0.10, `k3s-agent-1` 10.10.0.11, `k3s-agent-2` 10.10.0.12), k3s v1.37.2+k3s1, flannel (VXLAN), Traefik.
**Adres planı:** Pod CIDR `10.42.0.0/16` (node başına bir /24), Service CIDR `10.43.0.0/16`.

## Durum özeti

| Madde | Durum |
|---|---|
| tcpdump 8472/udp, Pod IP → Node IP | Yapıldı (bölüm 1) |
| iptables: KUBE-SERVICES → KUBE-SVC → KUBE-SEP (ClusterIP + NodePort) | Yapıldı (bölüm 2) |
| DNS: `resolv.conf`, `svc`, `svc.ns`, FQDN | Yapıldı (bölüm 3) |
| Default-deny NetworkPolicy ve geçen/geçmeyen trafik testi | Yapıldı (bölüm 4) |
| İkinci subnet + external IP'siz VM + IAP SSH + Cloud NAT | Yapıldı (bölüm 5, Case 2 ve Case 1 içinde) |
| Firewall soruları | Yanıtlandı (bölüm 6) |
| Case 1: internetten erişilebilir güvenli servis | Yapıldı (bölüm 7) |
| Case 2: katmanlı VM ortamı (prod-vpc) | Yapıldı, tek eksik log ekran görüntüsü (bölüm 8) |

**İçindekiler:** 1 Flannel/tcpdump, 2 Service zinciri, 3 DNS, 4 NetworkPolicy, 5 IAP + NAT, 6 Firewall soruları, 7 Case 1, 8 Case 2, 9 Temizlik.

---

## 1. Flannel VXLAN: tcpdump (8472/udp)

agent-1 üzerinde dış arayüz `ens4` dinlendi. Dış başlık node IP'lerini gösteriyor:

```text
sudo tcpdump -ni ens4 udp port 8472 -c 6
11:46:50.216209 IP 10.10.0.11.58732 > 10.10.0.12.8472: OTV, flags [I] (0x08), overlay 0, instance 1
IP 10.42.1.27.51054 > 10.42.2.33.6379: Flags [P.], ... length 14: RESP "ping"
11:46:50.216690 IP 10.10.0.12.40238 > 10.10.0.11.8472: OTV, flags [I] (0x08), overlay 0, instance 1
IP 10.42.2.33.6379 > 10.42.1.27.51054: Flags [P.], ... length 7: RESP "PONG"
```

İç paket (`-T vxlan` ile). `cli` Pod'u agent-2'de (10.42.2.37), web Pod'u agent-1'de (10.42.1.29):

```text
sudo tcpdump -ni ens4 udp port 8472 -T vxlan -l | grep --line-buffered 10.42.1.29 | head -8
IP 10.42.2.37.52378 > 10.42.1.29.80: Flags [S], ... options [mss 1370,sackOK,TS val ...]
IP 10.42.1.29.80 > 10.42.2.37.52378: Flags [S.], ...
IP 10.42.2.37.52378 > 10.42.1.29.80: Flags [P.], ... length 73
IP 10.42.1.29.80 > 10.42.2.37.52378: Flags [P.], ... length 231
```

**Gördüğüm:** Pod'lar arası her paket, node IP'leri arasında bir UDP paketinin (hedef port 8472) içinde taşınıyor. Dış başlıkta node IP'leri (10.10.0.11 ↔ 10.10.0.12), iç pakette Pod IP'leri (10.42.x.x) var. Pod IP'leri iç pakette hiç değişmiyor: bu NAT değil, kapsülleme. Node IP'leri sadece paketi taşıyan zarf. Dış UDP kaynak portu her yönde farklı (58732 / 40238), akıştan hash'leniyor. MSS 1370, çünkü `ens4` MTU'su 1460'tan 50 bayt VXLAN başlığı düşüyor. tcpdump 8472'yi "OTV" diye etiketliyor, başlık biçimi VXLAN ile aynı.

**Ek deney:** `deny-flannel` kuralıyla 8472/udp kapatılınca Pod'dan Pod'a `wget` timeout verdi, node'a `ping` ise çalışmaya devam etti. Kopan şey VPC değil, Pod ağını taşıyan VXLAN tüneliydi. Kural silinince tekrar çalıştı.

---

## 2. Service zinciri: KUBE-SERVICES → KUBE-SVC → KUBE-SEP

### ClusterIP (`training/web`, 10.43.88.27:80)

```text
-A KUBE-SERVICES -d 10.43.88.27/32 -p tcp -m comment --comment "training/web cluster IP" -m tcp --dport 80 -j KUBE-SVC-5KZMXAVSFVHPGUVN
-A KUBE-SVC-5KZMXAVSFVHPGUVN ! -s 10.42.0.0/16 -d 10.43.88.27/32 ... -j KUBE-MARK-MASQ
-A KUBE-SVC-5KZMXAVSFVHPGUVN -m comment --comment "training/web -> 10.42.0.27:80" -m statistic --mode random --probability 0.33333333349 -j KUBE-SEP-QOBBQAOO3XDGN6HK
-A KUBE-SVC-5KZMXAVSFVHPGUVN -m comment --comment "training/web -> 10.42.1.29:80" -m statistic --mode random --probability 0.50000000000 -j KUBE-SEP-HQWW36TGBA372HUI
-A KUBE-SVC-5KZMXAVSFVHPGUVN -m comment --comment "training/web -> 10.42.2.30:80" -j KUBE-SEP-RCDWO3SORRRKGBVA
-A KUBE-SEP-HQWW36TGBA372HUI -p tcp ... -j DNAT --to-destination 10.42.1.29:80
```

**Gördüğüm:** 10.43.88.27 hiçbir arayüzde yok, sadece iptables kuralında var. Paket `KUBE-SERVICES`'te eşleşir, `KUBE-SVC` zincirinde 3 Pod'a rastgele dağıtılır (1/3, kalanın 1/2'si, kalan hepsi: her Pod için eşit pay), ilgili `KUBE-SEP` zincirinde hedef IP gerçek Pod IP'siyle değişir (DNAT). Pod ağı dışından gelen paketler `KUBE-MARK-MASQ` ile işaretlenir, cevabın aynı yoldan dönmesi için kaynak adres de değiştirilir.

Önceki 30 istekli dağılım testi: 5 / 13 / 12. Dağıtım rastgele olduğu için eşit çıkmaz.

### NodePort (Traefik websecure, 443 → 30867)

```text
-A KUBE-NODEPORTS -p tcp -m comment --comment "kube-system/traefik:websecure" -m tcp --dport 30867 -j KUBE-EXT-CVG3OEGEH7H5P3HQ
-A KUBE-EXT-CVG3OEGEH7H5P3HQ -m comment --comment "masquerade traffic for kube-system/traefik:websecure external destinations" -j KUBE-MARK-MASQ
-A KUBE-EXT-CVG3OEGEH7H5P3HQ -j KUBE-SVC-CVG3OEGEH7H5P3HQ
-A KUBE-SVC-CVG3OEGEH7H5P3HQ -m comment --comment "kube-system/traefik:websecure -> 10.42.0.30:8443" -j KUBE-SEP-JYA6OPFASJH6JJZC
-A KUBE-SEP-JYA6OPFASJH6JJZC -p tcp ... -j DNAT --to-destination 10.42.0.30:8443
```

Test (server'dan agent-1'in NodePort'una): `curl -sk https://10.10.0.11:30867` → `404`. Traefik Pod'u server node'unda (10.42.0.30) olduğu halde agent-1 cevap verdi.

**Gördüğüm:** NodePort zinciri ClusterIP ile aynı `KUBE-SVC` / `KUBE-SEP` zincirini kullanıyor. Tek fark girişteki `KUBE-NODEPORTS` ve `KUBE-EXT` adımı (masquerade işareti). NodePort her node'da açık, Pod o node'da olmasa bile. 404 beklenen sonuç: Traefik'te bu isteğe uyan bir Ingress host'u yok, önemli olan cevabın gelmesi.

---

## 3. DNS

Pod içinden (`netshoot`, namespace `training`):

```text
search training.svc.cluster.local svc.cluster.local cluster.local europe-west4-a.c.project-e405de06-5d16-4631-864.internal c.project-e405de06-5d16-4631-864.internal google.internal
nameserver 10.43.0.10
options ndots:5

== web                              -> Address: 10.43.88.27
== web.training                     -> Address: 10.43.88.27
== web.training.svc                 -> Address: 10.43.88.27
== web.training.svc.cluster.local.  -> Address: 10.43.88.27
```

`default` namespace'indeki Pod'dan:

```text
nslookup web           -> *** Can't find web: No answer
nslookup web.training  -> Name: web.training.svc.cluster.local   Address: 10.43.88.27
```

**Gördüğüm:** `nameserver 10.43.0.10` CoreDNS'in Service IP'si (o da kube-proxy ile CoreDNS Pod'una DNAT edilir: `kube-dns:dns -> 10.42.0.26:53`). `ndots:5` ve `search` listesi yüzünden `web` yazınca sırayla `web.training.svc.cluster.local` denenir ve bulunur. `default` namespace'inde search `default.svc.cluster.local` ile başladığı için `web` bulunamıyor, `web.training` çözülüyor. `Got recursion not available` bir hata değil: CoreDNS kendi alanındaki cevaplarda recursion bayrağını açmıyor. `ndots:5` yüzünden `google.com` gibi bir dış isim önce search eklerinin hepsiyle denenir, bu gereksiz sorgu üretir.

---

## 4. NetworkPolicy

### YAML'lar

```yaml
# deny.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: training
spec:
  podSelector: {}
  policyTypes: [Ingress]
```

```yaml
# allow.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-web-ingress
  namespace: training
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes: [Ingress]
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: team-a
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
      podSelector:
        matchLabels:
          app.kubernetes.io/name: traefik
    ports:
    - protocol: TCP
      port: 80
```

```yaml
# egress.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: team-a-egress
  namespace: team-a
spec:
  podSelector:
    matchLabels:
      app: client
  policyTypes: [Egress]
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
      podSelector:
        matchLabels:
          k8s-app: kube-dns
    ports:
    - {protocol: UDP, port: 53}
    - {protocol: TCP, port: 53}
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: training
      podSelector:
        matchLabels:
          app: web
    ports:
    - {protocol: TCP, port: 80}
```

`from` içinde `-` ile başlayan her madde bir OR'dur. Traefik maddesinde `namespaceSelector` ve `podSelector` aynı maddede olduğu için AND'dir: "kube-system'deki ve Traefik etiketli Pod".

### Ingress testi (`wget -T 3 http://web.training`)

| Kaynak | Hedef | Policy yok | default-deny | allow-web-ingress sonrası |
|---|---|---|---|---|
| team-a client | web:80 | geçti | `Connection refused` | geçti |
| team-b client | web:80 | geçti | `Connection refused` | `Connection refused` |
| Traefik Pod'u | web:80 | geçti | (test edilmedi) | geçti |

### Egress testi (team-a client, `team-a-egress` uygulanmış)

| Test | Sonuç |
|---|---|
| `wget http://web.training` | HTML geldi |
| `wget http://example.com` | `can't connect to remote host (104.20.23.154): Connection refused` (isim çözüldü, bağlantı reddedildi) |
| DNS kuralı kaldırıldıktan sonra `wget http://web.training` | `bad address 'web.training'` |
| DNS kuralı kaldırıldıktan sonra `wget http://10.42.1.29` (Pod IP) | HTML geldi |

**Gördüğüm:** Bir Pod'a policy uygulanınca listede olmayan her şey reddediliyor. Bu k3s'te reddedilen paket sessizce düşmüyor, hemen `Connection refused` dönüyor. VPC firewall'unda ise aynı durum timeout verir: iki katmanın hata imzası farklı. Egress'te DNS iznini unutunca sorun "isim çözülemiyor" olarak görünüyor ama ağ açık: IP ile gidince erişim sağlanıyor. Policy, DNAT'tan sonraki paketi (Pod IP'sini) gördüğü için egress kuralında Service IP'si değil Pod etiketi seçilir.

---

## 5. İkinci subnet + external IP'siz VM + IAP SSH + Cloud NAT

Bu madde iki yerde yapıldı: Case 2'de `prod-vpc` (4 subnet, hiçbir VM'de external IP yok, IAP + Cloud NAT) ve Case 1'de mevcut k3s node'larından external IP kaldırıldı.

```text
# Case 2: prod-vpc, bastion'a IAP ile SSH ve NAT çıkışı
gcloud compute ssh bastion --zone=europe-west4-a --tunnel-through-iap --command="hostname; curl -s -m 5 ifconfig.me"
bastion.europe-west4-a.c.project-e405de06-5d16-4631-864.internal
34.13.148.173
```

```text
# Case 1: k3s node'ları, aynı NAT IP'si
k3s-server   34.12.148.76
k3s-agent-1  34.12.148.76
k3s-agent-2  34.12.148.76
```

Detaylı komutlar ve kanıtlar bölüm 7 (Case 1, adım 2) ve bölüm 8 (Case 2, Cloud NAT) içinde.

---

## 6. Firewall soruları

Başlangıçtaki kurallar (`k3s-vpc`):

```text
allow-api            INGRESS 1000   tcp:6443
allow-flannel        INGRESS 1000   udp:8472
allow-internal       INGRESS 1000   tcp, udp, icmp   (10.10.0.0/24)
allow-kubelet        INGRESS 1000   tcp:10250
allow-ssh            INGRESS 1000   tcp:22
allow-web            INGRESS 1000   tcp:80,443
allow-egress-internal EGRESS 1000   all
allow-egress-web     EGRESS  1000   tcp:80,443
deny-egress-all      EGRESS  65000  deny all
```

### Soru 1: `allow-flannel` ve `allow-kubelet`, `allow-internal` varken neden gerekli? Gerekmiyorsa ne yaparsın?

Gerekli değildi. `allow-internal`, 10.10.0.0/24'ten gelen tüm tcp/udp/icmp trafiğine izin veriyordu, 8472/udp ve 10250/tcp bunun içindeydi. Flannel ve kubelet kuralları fiilen sadece belgelendirme işlevi görüyordu.

Yaptığım: önce dar kurallar ekledim, sonra `allow-internal`'ı sildim:

```bash
gcloud compute firewall-rules create allow-k3s-internal-6443 --network=k3s-vpc --allow=tcp:6443 --source-ranges=10.10.0.0/24 --target-tags=k3s-server
gcloud compute firewall-rules create allow-icmp-internal --network=k3s-vpc --allow=icmp --source-ranges=10.10.0.0/24 --target-tags=k3s-node
gcloud compute firewall-rules delete allow-internal
```

Sonuç: üç node `Ready` kaldı, agent-2'deki Pod agent-1'deki Pod'a `wget` ile ulaştı (trafik 8472/udp'den geçiyor). Yan etki: server'dan agent-1'in NodePort'una doğrudan `curl https://10.10.0.11:30867` artık timeout veriyor (`000`, çıkış kodu 28). Daha önce `allow-internal` bunu açıyordu. Pod trafiği zaten VXLAN içinde taşındığı için node'lar arası serbest TCP'ye gerek yok. Her kuralın artık bir gerekçesi var: 6443 agent → server, 8472 Pod ağı, 10250 kubelet (API sunucusu → kubelet: `logs`, `exec`), icmp debug için.

### Soru 2: Egress 80/443'e kısılmış, VM'ler neden isim çözebiliyor?

VM'lerin DNS sunucusu GCP'nin metadata servisi (`169.254.169.254`). Bu adrese giden DNS trafiği VPC firewall'unun egress kurallarına tabi değil, GCP bu trafiğe her zaman izin veriyor. Bu yüzden `deny-egress-all` varken ve 53 hiçbir kuralda yokken isim çözümü çalışıyor.

```text
nameserver 127.0.0.53                       (systemd-resolved stub)
Current DNS Server: 169.254.169.254
nslookup google.com                         -> cevap geldi
curl -m 5 http://example.com:8080           -> Connection timed out after 5001 ms (çıkış kodu 28)
curl -m 5 -sI http://example.com | head -1  -> HTTP/1.1 200 OK
```

Egress kısıtı çalışıyor (80 açık, 8080 timeout), DNS ise firewall'dan bağımsız ayrı bir yoldan geçiyor. Aynı davranışı Case 2'de db VM'inde de gördüm (bölüm 8).

---

## 7. Case 1: İnternetten erişilebilir, güvenli servis

### Mimari

```mermaid
flowchart LR
  U[Internet] -->|HTTPS 443| LB[Global External HTTPS LB<br/>136.81.218.114<br/>Google-managed sertifika]
  LB -->|HTTP 31937| IG[k3s-ig<br/>server + agent-1 + agent-2]
  IG -->|NodePort| T[Traefik]
  T --> P[web Pod'lari]
  IAP[IAP 35.235.240.0/20] -->|22 / 6443| IG
  IG -->|cikis 80/443| NAT[Cloud NAT k3s-nat]
  S[k3s-server] -->|snapshot + token<br/>6 saatte bir| GCS[(GCS bucket<br/>lifecycle 7 gun)]
```

VM'lerde external IP yok. Girişin tek yolu LB, yönetimin tek yolu IAP.

### 7.1 Least-privilege service account'lar

Default compute SA (Editor rolü) kullanılmıyor. İki ayrı hesap:

| Hesap | Roller | Neden |
|---|---|---|
| `k3s-server-sa` (server) | `logging.logWriter`, `monitoring.metricWriter` (proje), `storage.objectUser` (**sadece snapshot bucket'ı**) | Log/metrik yazar, snapshot'ı bucket'a yükler. Proje geneli depolama yetkisi yok. |
| `k3s-agent-sa` (agent'lar) | `logging.logWriter`, `monitoring.metricWriter` | Agent'ların bucket'a erişmesi gerekmiyor. |

Kanıt: agent'tan bucket listeleme `HTTP 403` aldı, server aynı bucket'a yazabildi. VM'lere ayrıca dar erişim kapsamı (`--scopes`) verildi, agent'larda storage kapsamı hiç yok. SA değiştirmek için VM'ler durduruldu (`instances set-service-account`).

### 7.2 External IP kaldırma, IAP ve Cloud NAT

```bash
gcloud compute firewall-rules create allow-iap-k3s --network=k3s-vpc --allow=tcp:22,tcp:6443 --source-ranges=35.235.240.0/20 --target-tags=k3s-node
gcloud compute routers create k3s-router --network=k3s-vpc --region=europe-west4
gcloud compute routers nats create k3s-nat --router=k3s-router --region=europe-west4 --auto-allocate-nat-external-ips --nat-all-subnet-ip-ranges --enable-logging
# VM'ler durduruldu, SA değiştirildi, external IP kaldırıldı:
gcloud compute instances delete-access-config <VM> --zone=europe-west4-a --access-config-name=<ad>
gcloud compute addresses delete k3s-server-ip --region=europe-west4   # kullanılmayan static IP ücretlidir
```

**Doğrulama:** üç VM'den `curl ifconfig.me` aynı NAT adresini (34.12.148.76) döndürdü, `instances list` çıktısında `EXTERNAL_IP` sütunu boş.

`kubectl` artık IAP tüneli üzerinden çalışıyor. Kubeconfig'teki sunucu adresi `https://127.0.0.1:6443`:

```bash
gcloud compute start-iap-tunnel k3s-server 6443 --local-host-port=localhost:6443 --zone=europe-west4-a
```

IAP bir saat hareketsiz kalan oturumları kapattığı için tünel zaman zaman yeniden açılıyor.

### 7.3 Load balancer

```bash
gcloud compute addresses create k3s-lb-ip --global --ip-version=IPV4          # 136.81.218.114
# Traefik, host eşleşmeyen isteğe 404 döner. Health check 200 alsın diye bu host'a özel bir Ingress eklendi:
#   Ingress web-public (namespace training), host: 136-81-218-114.sslip.io -> svc web:80
gcloud compute firewall-rules create allow-lb-k3s --network=k3s-vpc --allow=tcp:31937 --source-ranges=130.211.0.0/22,35.191.0.0/16 --target-tags=k3s-node --enable-logging
gcloud compute instance-groups unmanaged create k3s-ig --zone=europe-west4-a
gcloud compute instance-groups unmanaged add-instances k3s-ig --zone=europe-west4-a --instances=k3s-server,k3s-agent-1,k3s-agent-2
gcloud compute instance-groups unmanaged set-named-ports k3s-ig --zone=europe-west4-a --named-ports=http:31937
gcloud compute health-checks create http k3s-hc --port=31937 --host=136-81-218-114.sslip.io --request-path=/
gcloud compute backend-services create k3s-backend --global --load-balancing-scheme=EXTERNAL_MANAGED --protocol=HTTP --port-name=http --health-checks=k3s-hc
gcloud compute backend-services add-backend k3s-backend --global --instance-group=k3s-ig --instance-group-zone=europe-west4-a
gcloud compute url-maps create k3s-map --default-service=k3s-backend
gcloud compute ssl-certificates create k3s-cert --domains=136-81-218-114.sslip.io --global
gcloud compute target-https-proxies create k3s-proxy --url-map=k3s-map --ssl-certificates=k3s-cert
gcloud compute forwarding-rules create k3s-fr --global --load-balancing-scheme=EXTERNAL_MANAGED --address=k3s-lb-ip --target-https-proxy=k3s-proxy --ports=443
```

Sonuç:

```text
get-health: k3s-server HEALTHY, k3s-agent-1 HEALTHY, k3s-agent-2 HEALTHY (port 31937)
k3s-cert:   136-81-218-114.sslip.io: ACTIVE
curl -s https://136-81-218-114.sslip.io/   ->  <h1>k3s training</h1> ...
```

**Neden böyle:**
- Backend, Traefik'in HTTP NodePort'u (31937). NodePort her node'da açık olduğu için Pod hangi node'da olursa olsun üç node da sağlıklı görünüyor.
- Health check'e `Host` başlığı verildi ve o host için bir Ingress eklendi, çünkü Traefik eşleşen Ingress yoksa 404 döner, health check ise 200 bekler.
- Sertifika Google-managed. Domain'im olmadığı için `<LB-IP>.sslip.io` (IP adresini içinde taşıyan ücretsiz bir DNS servisi) kullandım ve sertifika `ACTIVE` oldu. Bu üçüncü taraf bir servis, üretimde kendi domain'im olmalı.
- `allow-lb-k3s` yalnızca Google'ın LB/health check aralıklarına ve yalnızca 31937'ye açık.

### 7.4 Firewall'un son hali ve neden

Silinen kurallar: `allow-ssh` ve `allow-api` (Cloud Shell IP'sine bağlıydı, her oturumda değişiyordu, yerini IAP aldı) ile `allow-web` (80/443, 0.0.0.0/0; node'larda external IP kalmadı, tek giriş LB).

| Kural | Yön | İzin | Kaynak → Hedef | Neden |
|---|---|---|---|---|
| allow-iap-k3s | ingress | tcp:22, 6443 | 35.235.240.0/20 → k3s-node | Yönetim yalnızca IAP üzerinden |
| allow-lb-k3s | ingress | tcp:31937 | 130.211.0.0/22, 35.191.0.0/16 → k3s-node | Yalnızca LB ve health check trafiği |
| allow-k3s-internal-6443 | ingress | tcp:6443 | 10.10.0.0/24 → k3s-server | Agent'ların API sunucusuna bağlanması |
| allow-flannel | ingress | udp:8472 | k3s-node → k3s-node | Pod ağı (VXLAN) |
| allow-kubelet | ingress | tcp:10250 | k3s-node → k3s-node | API sunucusu → kubelet (logs, exec) |
| allow-icmp-internal | ingress | icmp | 10.10.0.0/24 → k3s-node | Hata ayıklama |
| allow-egress-web | egress | tcp:80,443 | k3s-node | NAT üzerinden imaj/paket indirme, GCS |
| allow-egress-internal | egress | all | k3s-node → iç ağ | Node'lar arası trafik |
| deny-egress-all | egress | deny (65000) | k3s-node | Gerisi kapalı |

### 7.5 Snapshot yedekleme ve lifecycle

**Bulgu:** Küme SQLite kullanıyordu (`state.db`), bu yüzden `k3s etcd-snapshot` çalışmazdı. `cluster-init: true` ile sunucu yeniden başlatılınca k3s veriyi etcd'ye taşıdı (log: `Migrating content from sqlite to etcd`, node rolü `control-plane,etcd` oldu). Önce `db/`, `token` ve `tls` klasörlerinin tar yedeği (3.5 MB) alındı.

- **Bucket:** `project-e405de06-5d16-4631-864-k3s-snapshots`, `europe-west4`, uniform bucket-level access, lifecycle: `Delete` / `age: 7`.
- **Yöntem:** `/usr/local/bin/k3s-snap-gcs.sh` snapshot alır, VM'in metadata servisinden aldığı kısa ömürlü OAuth token'ı ile GCS JSON API'sine yükler. VM'de uzun ömürlü anahtar (HMAC vb.) saklanmıyor, yetki yalnızca `k3s-server-sa`'dan geliyor. Zamanlayıcı: `k3s-snap-gcs.timer`, her 6 saatte bir.
- **Token:** Snapshot'ı başka bir makinede açmak için `/var/lib/rancher/k3s/server/token` şart. Script her çalışmada token'ı `server-token` adıyla yüklüyor. Yeniden yüklendiği için lifecycle'ın 7 günlük silmesi bu nesneyi hedeflemiyor.
- **Güvenlik notu:** Snapshot + token birlikte CA özel anahtarlarına erişim verir. Bucket yalnızca bu SA'ya ve proje sahiplerine açık. Gerçek ortamda ayrıca şifreleme ve ayrı bir yedek hesabı kullanılmalı.

### 7.6 Restore testi: sunucuyu sil, snapshot'tan geri getir

**Kanıt işaretleri:** Restore öncesi iki ConfigMap oluşturdum: `marker-before` (snapshot'tan önce) ve `marker-after` (snapshot'tan sonra). Kullanılan snapshot: `auto-k3s-server-1796655705`.

```bash
# 1) Kanıt: marker-before oluştur -> yedek al -> marker-after oluştur
# 2) Felaket: sunucuyu diskiyle sil, aynı IP/etiket/SA ile yeniden oluştur
gcloud compute instances delete k3s-server --zone=europe-west4-a --delete-disks=all --quiet
gcloud compute instances create k3s-server --zone=europe-west4-a --machine-type=e2-medium --subnet=k3s-subnet \
  --private-network-ip=10.10.0.10 --no-address --tags=k3s-node,k3s-server \
  --service-account=k3s-server-sa@PROJE.iam.gserviceaccount.com --scopes=storage-rw,logging-write,monitoring-write \
  --image-family=ubuntu-2404-lts-amd64 --image-project=ubuntu-os-cloud --boot-disk-size=30GB
# 3) Yeni VM'de (IAP SSH): en yeni snapshot ve server-token GCS'ten indirilir (metadata token ile).
#    /etc/rancher/k3s/config.yaml: token, node-ip, advertise-address, cluster-init
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION='v1.37.2+k3s1' INSTALL_K3S_SKIP_START=true sh -s - server
k3s server --cluster-reset --cluster-reset-restore-path=/root/restore/auto-k3s-server-1796655705
systemctl start k3s
# 4) Agent'lar yeniden başlatıldı (k3s-agent-1 ve k3s-agent-2)
sudo systemctl restart k3s-agent
```

Sonuç:

```text
kubectl get nodes        -> k3s-server, k3s-agent-1, k3s-agent-2: Ready
kubectl -n training get configmap marker-before marker-after
   marker-before   1   6m19s                                      (var)
   Error from server (NotFound): configmaps "marker-after" not found   (yok)
curl -s https://136-81-218-114.sslip.io/   ->  <h1>k3s training</h1> ...
```

`marker-before` var, `marker-after` yok: küme snapshot'ın alındığı ana döndü. LB restore sonrası yine uygulama sayfasını döndürdü. Traefik Pod'u silinen server node'unda çalıştığı için bu, yeni sunucunun ayağa kalktığının da kanıtı.

**Sınırlar ve gözlemler:**
- Snapshot yalnızca küme nesnelerini (Deployment, ConfigMap, Ingress, Secret vb.) içerir. `local-path` ile server diskinde duran PVC verisi silinen diskle birlikte gitti. Restore etcd'yi kurtarır, node-yerel volume verisini kurtarmaz.
- Yeni diskte konteyner imajları yeniden indirildi (egress 443, Cloud NAT üzerinden).
- Aynı adlı yeni node kaydı sorun çıkarmadı (`duplicate hostname` hatası görülmedi).
- Restore sırasında kümeyi izleyen dış istemciler (kubectl tüneli) kapatıldı.

---

## 8. Case 2: Katmanlı VM ortamı (prod-vpc)

**Durum:** tamamlandı. Tek eksik: Logs Explorer ekran görüntüsü (aşağıda yer tutucu var).

### Mimari

```mermaid
flowchart LR
  I[Internet] -->|443| LB[Global HTTPS LB<br/>Google-managed sertifika]
  LB -->|443| N[nginx<br/>dmz 10.20.1.10]
  N -->|8080| A[app<br/>app 10.20.2.10]
  A -->|5432 db.internal| D[postgres<br/>db 10.20.3.10]
  IAP[IAP 35.235.240.0/20] -->|22| B[bastion<br/>mgmt 10.20.4.10]
  B -->|22| N
  B -->|22| A
  B -->|22| D
  A -->|80/443| NAT[Cloud NAT<br/>sadece app + mgmt]
  B --> NAT
```

Hiçbir VM'in external IP'si yok:

```text
NAME      SUBNETWORK  NETWORK_IP   EXTERNAL_IP  EMAIL
app       app         10.20.2.10                sa-app@...
bastion   mgmt        10.20.4.10                sa-bastion@...
nginx     dmz         10.20.1.10                sa-nginx@...
postgres  db          10.20.3.10                sa-postgres@...
```

### 8.1 Kurulum

`prod-vpc` (custom mod), subnet'ler: dmz 10.20.1.0/24, app 10.20.2.0/24, db 10.20.3.0/24, mgmt 10.20.4.0/24. Her VM'e ayrı service account (`sa-nginx`, `sa-app`, `sa-postgres`, `sa-bastion`), rolsüz, `--no-scopes`. VM'ler `e2-micro`, `--no-address`.

```bash
gcloud compute networks create prod-vpc --subnet-mode=custom
gcloud compute networks subnets create dmz  --network=prod-vpc --region=europe-west4 --range=10.20.1.0/24
gcloud compute networks subnets create app  --network=prod-vpc --region=europe-west4 --range=10.20.2.0/24
gcloud compute networks subnets create db   --network=prod-vpc --region=europe-west4 --range=10.20.3.0/24
gcloud compute networks subnets create mgmt --network=prod-vpc --region=europe-west4 --range=10.20.4.0/24
```

**Not:** `sa-db` adı 6 karakterden kısa olduğu için reddedildi (hesap ID'si 6-30 karakter olmalı). İlk denemede postgres VM'i geçici bir hesapla açıldı, sonra `sa-postgres` oluşturulup VM durdurularak (`set-service-account`) değiştirildi ve geçici hesaplar silindi. Firewall kuralları service account'a bağlı olduğu için hangi VM'in hangi hesabı taşıdığını `gcloud compute instances describe` ile doğruladım.

**Yazılımlar** (kurulum sırasında NAT tüm subnet'lere açıktı): nginx 443'te kendi imzalı sertifikayla `proxy_pass http://10.20.2.10:8080`. app basit bir Python HTTP servisi (`/` → `app ok`, `/db` → `db.internal:5432`'ye TCP bağlantısı dener). postgresql 16 (`listen_addresses='*'`, `pg_hba` sadece 10.20.2.0/24).

### 8.2 Firewall kuralları (hepsi service account bazlı, logging açık)

```text
NAME               DIR      PRI    ALLOW        SRC_SA / SRC_RANGE                          TARGET_SA
dmz-in-443         INGRESS  1000   tcp:443      130.211.0.0/22, 35.191.0.0/16 (LB)          sa-nginx
app-in-8080        INGRESS  1000   tcp:8080     sa-nginx                                    sa-app
db-in-5432         INGRESS  1000   tcp:5432     sa-app                                      sa-postgres
mgmt-ssh           INGRESS  1000   tcp:22       sa-bastion                                  sa-nginx, sa-app, sa-postgres
iap-ssh-bastion    INGRESS  1000   tcp:22       35.235.240.0/20 (IAP)                       sa-bastion
egress-nginx-app   EGRESS   1000   tcp:8080     -> 10.20.2.0/24                             sa-nginx
egress-app-db      EGRESS   1000   tcp:5432     -> 10.20.3.0/24                             sa-app
egress-app-web     EGRESS   1000   tcp:80,443   -> 0.0.0.0/0 (NAT üzerinden)                sa-app
egress-bastion-ssh EGRESS   1000   tcp:22       -> 10.20.0.0/16                             sa-bastion
deny-all-egress    EGRESS   65000  deny all     -> 0.0.0.0/0                                (hepsi)
```

Ingress tarafında "gerisi default deny" GCP'nin örtük kuralıyla sağlanıyor. Hepsinde `LOG: True`.

**Neden service account, network tag değil?** Network tag'i VM üzerinde `setTags` yetkisi olan herkes değiştirebilir. Bir VM'e "db" etiketi eklemek firewall kapısını açar. Service account ise IAM ile korunur: VM'in hesabını değiştirmek ayrı bir yetki ister ve değişiklik denetlenebilir. Kural kimliğe bağlı olduğu için VM'in IP'si ya da adı değişse de geçerli kalır.

**Egress notları:** Egress kurallarında hedef (destination) olarak service account kullanılamıyor, sadece IP aralığı. Kaynak tarafı `--target-service-accounts` ile seçiliyor. `egress-app-web` app'in "ihtiyacı olan yer": paket güncellemesi için 80/443, NAT üzerinden. İstenirse hedef aralık paket deposu IP'leriyle daha da daraltılabilir. DNS bu kuralların dışında çalışır (metadata servisi `169.254.169.254`).

### 8.3 Cloud NAT

```text
gcloud compute routers nats update prod-nat --router=prod-router --region=europe-west4 --nat-custom-subnet-ip-ranges=app,mgmt
sourceSubnetworkIpRangesToNat: LIST_OF_SUBNETWORKS
subnetworks: app (PRIMARY_IP_RANGE), mgmt (PRIMARY_IP_RANGE)
```

Kurulum için başta tüm subnet'ler NAT'taydı, sonra sadece app ve mgmt'ye daraltıldı. db (ve dmz) NAT'ta değil.

### 8.4 Private DNS

```bash
gcloud dns managed-zones create internal-zone --dns-name="internal." --visibility=private --networks=prod-vpc --description="prod private zone"
gcloud dns record-sets create db.internal. --zone=internal-zone --type=A --ttl=300 --rrdatas=10.20.3.10
```

```text
app$ getent hosts db.internal   ->  10.20.3.10      db.internal
```

`internal.` zone'u kabul edildi, sorun çıkmadı.

**Önce / sonra (app → db.internal:5432):**
- Kural yokken: `db error: timed out` (isim çözülüyor, bağlantı kurulamıyor).
- `db-in-5432` sonrası: `db ok`.

Benzer şekilde nginx → app:8080 kuraldan önce cevap vermedi (curl boş döndü), `app-in-8080` sonrası `app ok`.

### 8.5 Kuralların çalıştığının kanıtı

| Test | Beklenen | Gerçek çıktı |
|---|---|---|
| nginx → app:8080 | geçer | `app ok` |
| app → db.internal:5432 | geçer | `db ok` |
| nginx → db:5432 | timeout | `nc: connect to 10.20.3.10 port 5432 (tcp) timed out`, `exit=1` |
| app → nginx:443 | timeout | `timed out`, `exit=1` |
| bastion → nginx / app / db :22 | geçer | üçü `succeeded!` |
| bastion → db:5432 | timeout | `timed out`, `exit=1` |
| app → internet 443 (NAT) | geçer | `200` (`https://example.com`) |
| app → 1.1.1.1:25 | timeout | `timed out`, `exit=1` (app sadece 80/443'e çıkabilir) |
| postgres → internet | timeout | `000`, `exit=28` |
| nginx → internet | timeout | `000`, `exit=28` |
| postgres → DNS (`getent hosts google.com`) | çözülür | adresler döndü (DNS firewall dışında) |

**IAP:** Kurulum için geçici `tmp-iap-setup` kuralı (IAP → tüm VM'ler :22) vardı. Silindikten sonra nginx'e IAP SSH başarısız oldu (`ssh exited with return code [255]`), bastion'a bağlanma çalıştı. Tek giriş kapısı bastion.

**DNS notu:** Egress `deny-all` olmasına rağmen db isim çözebiliyor. VM'lerin DNS sunucusu GCP metadata servisi (`169.254.169.254`) ve bu trafik VPC firewall'una tabi değil.

### 8.6 Internet → dmz: sadece 443 (canlı kanıt)

VM'lerde external IP olmadığı için internetten giriş global bir HTTPS Load Balancer ile yapıldı: unmanaged instance group (`dmz-ig`, nginx) → HTTPS health check (443) → backend service (`EXTERNAL_MANAGED`, HTTPS) → URL map → HTTPS proxy → forwarding rule (443).

```text
get-health:  healthState: HEALTHY  (instance nginx, 10.20.1.10, port 443)
curl -s http://130.211.15.119/            ->  exit=56   (80'de dinleyici yok, bağlantı sıfırlandı)
curl -s https://130-211-15-119.sslip.io/  ->  app ok
issuer: C=US; O=Google Trust Services; CN=WR3
```

Önce kendi imzalı bir sertifika bağlandı, sonra `130-211-15-119.sslip.io` için Google-managed sertifika oluşturuldu (`PROVISIONING` → `ACTIVE`). İstek internetten LB'ye, nginx'e, app'e ulaştı. `curl` çıkış kodu 56 "bağlantı sıfırlandı" demek: LB sadece 443 için forwarding rule içeriyor.

### 8.7 Firewall log kanıtı

> *Ekran görüntüsü buraya: Logs Explorer, filtre `resource.type="gce_subnetwork"` ve `logName:"compute.googleapis.com%2Ffirewall"`, örnek kayıtlar: `deny-all-egress`, `db-in-5432`.*

### 8.8 Ek şema: iki VPC, peering, çakışan CIDR, private DNS

```mermaid
flowchart LR
  subgraph A[app-vpc 10.30.0.0/16]
    VA[app VM]
  end
  subgraph D[data-vpc 10.40.0.0/16]
    VD[db VM]
  end
  A <-->|VPC peering| D
  Z[(Cloud DNS private zone<br/>db.internal)]
  Z --- A
  Z --- D
```

**Çakışan CIDR:** Peering, çakışan subnet aralıklarıyla kurulamaz. Çözüm sırası: (1) bir tarafı yeniden IP'lemek, (2) mümkün değilse Private Service Connect ile yalnızca gereken servisi yayınlamak (IP'ler çakışsa da çalışır), (3) NAT'lı bir ağ ürünü kullanmak. Peering transitive değildir: A↔B ve B↔C varsa A↔C kendiliğinden olmaz.

**DNS:** Peering iç isim çözümünü otomatik paylaşmaz. Private zone iki VPC'ye de bağlanır ya da DNS peering zone kullanılır.

---

## 9. Temizlik ve maliyet (LB ve NAT ücretli)

**Son tarih: 2026-12-14.** Toplantıda gösterildikten sonra silinecek.

### Case 1

```bash
gcloud compute forwarding-rules delete k3s-fr --global --quiet
gcloud compute target-https-proxies delete k3s-proxy --quiet
gcloud compute url-maps delete k3s-map --quiet
gcloud compute backend-services delete k3s-backend --global --quiet
gcloud compute health-checks delete k3s-hc --quiet
gcloud compute ssl-certificates delete k3s-cert --global --quiet
gcloud compute addresses delete k3s-lb-ip --global --quiet
gcloud compute instance-groups unmanaged delete k3s-ig --zone=europe-west4-a --quiet
gcloud compute routers nats delete k3s-nat --router=k3s-router --region=europe-west4 --quiet
gcloud compute routers delete k3s-router --region=europe-west4 --quiet
gcloud storage rm -r gs://project-e405de06-5d16-4631-864-k3s-snapshots
```

### Case 2

```bash
gcloud compute forwarding-rules delete dmz-fr --global --quiet
gcloud compute target-https-proxies delete dmz-proxy --quiet
gcloud compute url-maps delete dmz-map --quiet
gcloud compute backend-services delete dmz-backend --global --quiet
gcloud compute health-checks delete dmz-hc --quiet
gcloud compute ssl-certificates delete lb-managed lb-selfsigned --global --quiet
gcloud compute addresses delete dmz-ip --global --quiet
gcloud compute instance-groups unmanaged delete dmz-ig --zone=europe-west4-a --quiet
gcloud compute routers nats delete prod-nat --router=prod-router --region=europe-west4 --quiet
gcloud compute routers delete prod-router --region=europe-west4 --quiet
gcloud compute instances delete nginx app postgres bastion --zone=europe-west4-a --quiet
gcloud dns record-sets delete db.internal. --zone=internal-zone --type=A
gcloud dns managed-zones delete internal-zone
```

Lab VM'leri (3 x e2-medium) kullanılmadığında `gcloud compute instances stop` ile durdurulabilir (disk ücreti kalır). Kontrol: `gcloud compute addresses list` (kullanılmayan adres kalmamalı) ve Billing > Overview.
