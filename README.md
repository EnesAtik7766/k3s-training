<h1>1. Flannel VXLAN: tcpdump (8472/udp)</h1>
sudo tcpdump -ni ens4 udp port 8472 -c 6
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on ens4, link-type EN10MB (Ethernet), snapshot length 262144 bytes
11:46:50.216209 IP 10.10.0.11.58732 > 10.10.0.12.8472: OTV, flags [I] (0x08), overlay 0, instance 1
IP 10.42.1.27.51054 > 10.42.2.33.6379: Flags [P.], seq 4032661772:4032661786, ack 842041495, win 125, options [nop,nop,TS val 608283425 ecr 2652091809], length 14: RESP "ping"
11:46:50.216690 IP 10.10.0.12.40238 > 10.10.0.11.8472: OTV, flags [I] (0x08), overlay 0, instance 1
IP 10.42.2.33.6379 > 10.42.1.27.51054: Flags [P.], seq 1:8, ack 14, win 128, options [nop,nop,TS val 2652094810 ecr 608283425], length 7: RESP "PONG"
11:46:50.216799 IP 10.10.0.11.58732 > 10.10.0.12.8472: OTV, flags [I] (0x08), overlay 0, instance 1
IP 10.42.1.27.51054 > 10.42.2.33.6379: Flags [.], ack 8, win 125, options [nop,nop,TS val 608283426 ecr 2652094810], length 0
11:46:53.217241 IP 10.10.0.11.58732 > 10.10.0.12.8472: OTV, flags [I] (0x08), overlay 0, instance 1
IP 10.42.1.27.51054 > 10.42.2.33.6379: Flags [P.], seq 14:28, ack 8, win 125, options [nop,nop,TS val 608286426 ecr 2652094810], length 14: RESP "ping"
11:46:53.217655 IP 10.10.0.12.40238 > 10.10.0.11.8472: OTV, flags [I] (0x08), overlay 0, instance 1
IP 10.42.2.33.6379 > 10.42.1.27.51054: Flags [P.], seq 8:15, ack 28, win 128, options [nop,nop,TS val 2652097811 ecr 608286426], length 7: RESP "PONG"
11:46:53.217755 IP 10.10.0.11.58732 > 10.10.0.12.8472: OTV, flags [I] (0x08), overlay 0, instance 1
IP 10.42.1.27.51054 > 10.42.2.33.6379: Flags [.], ack 15, win 125, options [nop,nop,TS val 608286427 ecr 2652097811], length 0
6 packets captured
6 packets received by filter
0 packets dropped by kernel
<br>
<br>
sudo tcpdump -ni ens4 udp port 8472 -T vxlan -l | grep --line-buffered 10.42.1.29 | head -8
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on ens4, link-type EN10MB (Ethernet), snapshot length 262144 bytes
IP 10.42.2.37.52378 > 10.42.1.29.80: Flags [S], seq 4069457458, win 64390, options [mss 1370,sackOK,TS val 253883778 ecr 0,nop,wscale 9], length 0
IP 10.42.1.29.80 > 10.42.2.37.52378: Flags [S.], seq 2410671104, ack 4069457459, win 65184, options [mss 1370,sackOK,TS val 3952081883 ecr 253883778,nop,wscale 9], length 0
IP 10.42.2.37.52378 > 10.42.1.29.80: Flags [.], ack 1, win 126, options [nop,nop,TS val 253883779 ecr 3952081883], length 0
IP 10.42.2.37.52378 > 10.42.1.29.80: Flags [P.], seq 1:74, ack 1, win 126, options [nop,nop,TS val 253883780 ecr 3952081883], length 73
IP 10.42.1.29.80 > 10.42.2.37.52378: Flags [.], ack 74, win 128, options [nop,nop,TS val 3952081884 ecr 253883780], length 0
IP 10.42.1.29.80 > 10.42.2.37.52378: Flags [P.], seq 1:232, ack 74, win 128, options [nop,nop,TS val 3952081885 ecr 253883780], length 231
IP 10.42.1.29.80 > 10.42.2.37.52378: Flags [FP.], seq 232:302, ack 74, win 128, options [nop,nop,TS val 3952081885 ecr 253883780], length 70
IP 10.42.2.37.52378 > 10.42.1.29.80: Flags [.], ack 232, win 126, options [nop,nop,TS val 253883781 ecr 3952081885], length 0
117 packets captured
117 packets received by filter
0 packets dropped by kernel

Gördüğüm:
Pod'lar arası her paket, node IP'leri arasında bir UDP paketinin içinde taşınıyor.
Dış başlıkta node IP'leri, iç pakette Pod IP'leri var.
Pod IP'leri iç pakette hiç değişmiyor, yani bu NAT değil, kapsülleme: node IP'leri sadece paketi taşıyan zarf. 
Dış UDP kaynak portu her yönde farklı, akıştan hash'leniyor.

<h1>2. Service zinciri: KUBE-SERVICES → KUBE-SVC → KUBE-SEP</h1>
sudo iptables-save -t nat | grep -E "KUBE-EXT-CVG3OEGEH7H5P3HQ|KUBE-SVC-CVG3OEGEH7H5P3HQ|KUBE-SEP-JYA6OPFASJH6JJZC"
:KUBE-EXT-CVG3OEGEH7H5P3HQ - [0:0]
:KUBE-SEP-JYA6OPFASJH6JJZC - [0:0]
:KUBE-SVC-CVG3OEGEH7H5P3HQ - [0:0]
-A KUBE-EXT-CVG3OEGEH7H5P3HQ -m comment --comment "masquerade traffic for kube-system/traefik:websecure external destinations" -j KUBE-MARK-MASQ
-A KUBE-EXT-CVG3OEGEH7H5P3HQ -j KUBE-SVC-CVG3OEGEH7H5P3HQ
-A KUBE-NODEPORTS -d 127.0.0.0/8 -p tcp -m comment --comment "kube-system/traefik:websecure" -m tcp --dport 30867 -m nfacct --nfacct-name  localhost_nps_accepted_pkts -j KUBE-EXT-CVG3OEGEH7H5P3HQ
-A KUBE-NODEPORTS -p tcp -m comment --comment "kube-system/traefik:websecure" -m tcp --dport 30867 -j KUBE-EXT-CVG3OEGEH7H5P3HQ
-A KUBE-SEP-JYA6OPFASJH6JJZC -s 10.42.0.30/32 -m comment --comment "kube-system/traefik:websecure" -j KUBE-MARK-MASQ
-A KUBE-SEP-JYA6OPFASJH6JJZC -p tcp -m comment --comment "kube-system/traefik:websecure" -m tcp -j DNAT --to-destination 10.42.0.30:8443
-A KUBE-SERVICES -d 10.43.154.172/32 -p tcp -m comment --comment "kube-system/traefik:websecure cluster IP" -m tcp --dport 443 -j KUBE-SVC-CVG3OEGEH7H5P3HQ
-A KUBE-SERVICES -d 10.10.0.10/32 -p tcp -m comment --comment "kube-system/traefik:websecure loadbalancer IP" -m tcp --dport 443 -j KUBE-EXT-CVG3OEGEH7H5P3HQ
-A KUBE-SERVICES -d 10.10.0.11/32 -p tcp -m comment --comment "kube-system/traefik:websecure loadbalancer IP" -m tcp --dport 443 -j KUBE-EXT-CVG3OEGEH7H5P3HQ
-A KUBE-SERVICES -d 10.10.0.12/32 -p tcp -m comment --comment "kube-system/traefik:websecure loadbalancer IP" -m tcp --dport 443 -j KUBE-EXT-CVG3OEGEH7H5P3HQ
-A KUBE-SVC-CVG3OEGEH7H5P3HQ ! -s 10.42.0.0/16 -d 10.43.154.172/32 -p tcp -m comment --comment "kube-system/traefik:websecure cluster IP" -m tcp --dport 443 -j KUBE-MARK-MASQ
-A KUBE-SVC-CVG3OEGEH7H5P3HQ -m comment --comment "kube-system/traefik:websecure -> 10.42.0.30:8443" -j KUBE-SEP-JYA6OPFASJH6JJZC

Gördüğüm: 
10.43.88.27 hiçbir arayüzde yok, sadece iptables kuralında var. 
Paket KUBE-SERVICES'te eşleşir, KUBE-SVC zincirinde 3 Pod'a rastgele dağıtılır (1/3, kalanın 1/2'si, kalan hepsi, yani her Pod için eşit pay), ilgili KUBE-SEP zincirinde hedef IP gerçek Pod IP'siyle değiştirilir (DNAT). 
Pod ağı dışından gelen paketler KUBE-MARK-MASQ ile işaretlenir, cevap yolunun aynı yoldan dönmesi için kaynak adres de değiştirilir.

Önceki 30 istekli dağılım testi: 5 (10.42.0.15), 13 (10.42.1.11), 12 (10.42.2.17). Rastgele dağıtım olduğu için eşit çıkmaz. (Pod IP'leri o zamandan beri Pod'ların yeniden oluşmasıyla değişti.)

<h1>3. DNS</h1>
cat /etc/resolv.conf; resolvectl status | head -15
nslookup google.com
curl -m 5 http://example.com:8080 ; echo "çıkış kodu: $?"
# This is /run/systemd/resolve/stub-resolv.conf managed by man:systemd-resolved(8).
# Do not edit.
#
# This file might be symlinked as /etc/resolv.conf. If you're looking at
# /etc/resolv.conf and seeing this text, you have followed the symlink.
#
# This is a dynamic resolv.conf file for connecting local clients to the
# internal DNS stub resolver of systemd-resolved. This file lists all
# configured search domains.
#
# Run "resolvectl status" to see details about the uplink DNS servers
# currently in use.
#
# Third party programs should typically not access this file directly, but only
# through the symlink at /etc/resolv.conf. To manage man:resolv.conf(5) in a
# different way, replace this symlink by a static file or a different symlink.
#
# See man:systemd-resolved.service(8) for details about the supported modes of
# operation for /etc/resolv.conf.

nameserver 127.0.0.53
options edns0 trust-ad
search europe-west4-a.c.project-e405de06-5d16-4631-864.internal c.project-e405de06-5d16-4631-864.internal google.internal
Global
         Protocols: -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
  resolv.conf mode: stub
Current DNS Server: 169.254.169.254
       DNS Servers: 169.254.169.254
        DNS Domain: ~local

Link 2 (ens4)
    Current Scopes: DNS
         Protocols: +DefaultRoute -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
Current DNS Server: 169.254.169.254
       DNS Servers: 169.254.169.254
        DNS Domain: europe-west4-a.c.project-e405de06-5d16-4631-864.internal
                    c.project-e405de06-5d16-4631-864.internal google.internal

Server:         127.0.0.53
Address:        127.0.0.53#53

Non-authoritative answer:
Name:   google.com
Address: 192.178.156.138
Name:   google.com
Address: 192.178.156.113
Name:   google.com
Address: 192.178.156.100
Name:   google.com
Address: 192.178.156.101
Name:   google.com
Address: 192.178.156.102
Name:   google.com
Address: 192.178.156.139
Name:   google.com
Address: 2a00:1450:4013:c1a::65
Name:   google.com
Address: 2a00:1450:4013:c1a::66
Name:   google.com
Address: 2a00:1450:4013:c1a::8a
Name:   google.com
Address: 2a00:1450:4013:c1a::64

curl: (28) Connection timed out after 5001 milliseconds
çıkış kodu: 28

Gördüğüm: 
nameserver 10.43.0.10 
CoreDNS'in Service IP'si (o da kube-proxy ile CoreDNS Pod'una DNAT edilir: kube-dns:dns -> 10.42.0.26:53). 
ndots:5 ve search listesi yüzünden web yazınca sırayla web.training.svc.cluster.local denenir ve bulunur. 
default namespace'inde search default.svc.cluster.local ile başladığı için web bulunamıyor, web.training ise çözülüyor.

<h1>4. NetworkPolicy</h1>
# deny.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: training
spec:
  podSelector: {}
  policyTypes: [Ingress]
---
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
---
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

Test sonuçları (wget -T 3 http://web.training)
Kaynak	Hedef	Policy yok	default-deny	allow-web-ingress sonrası
team-a client	web:80	geçti	Connection refused	geçti
team-b client	web:80	geçti	Connection refused	Connection refused
Traefik Pod'u	web:80	geçti	(test edilmedi)	geçti
Egress (team-a client, team-a-egress uygulanmış):

Test	Sonuç
wget http://web.training	HTML geldi
wget http://example.com	can't connect to remote host (104.20.23.154): Connection refused (isim çözüldü, bağlantı reddedildi)
DNS kuralı kaldırıldıktan sonra wget http://web.training	bad address 'web.training'
DNS kuralı kaldırıldıktan sonra wget http://10.42.1.29 (Pod IP)	HTML geldi

Gördüğüm: 
Bir Pod'a policy uygulanınca listede olmayan her şey reddediliyor. 
Bu k3s'te reddedilen paket sessizce düşmüyor, Connection refused olarak hemen dönüyor. 
VPC firewall'unda ise aynı durum timeout verir, iki katmanın hata imzası farklı. 
Egress'te DNS iznini unutunca sorun "isim çözülemiyor" olarak görünüyor ama ağ aslında açık: IP ile gidince erişim sağlanıyor. 
Policy, DNAT'tan sonraki paketi (Pod IP'sini) gördüğü için egress kuralında Service IP'si değil Pod etiketi seçilir.


<h1>6. Firewall soruları</h1>
Mevcut firewall (egress dahil):

allow-api            INGRESS 1000   tcp:6443
allow-flannel        INGRESS 1000   udp:8472
allow-kubelet        INGRESS 1000   tcp:10250
allow-ssh            INGRESS 1000   tcp:22
allow-web            INGRESS 1000   tcp:80,443
allow-egress-internal EGRESS 1000   all
allow-egress-web     EGRESS  1000   tcp:80,tcp:443
deny-egress-all      EGRESS  65000  all (deny)

Soru 1: allow-flannel ve allow-kubelet, allow-internal varken neden gerekli? Gerekmiyorsa ne yaparsın?
Gerekli değildi. allow-internal, 10.10.0.0/24'ten gelen tüm tcp, udp ve icmp trafiğine izin veriyordu, 8472/udp ve 10250/tcp bunun içindeydi. 
Flannel ve kubelet kuralları fiilen sadece belgelendirme işlevi görüyordu.

Yaptığım: önce dar kurallar ekledim, sonra allow-internal'ı sildim:

gcloud compute firewall-rules create allow-k3s-internal-6443 --network=k3s-vpc --allow=tcp:6443 --source-ranges=10.10.0.0/24 --target-tags=k3s-server
gcloud compute firewall-rules create allow-icmp-internal --network=k3s-vpc --allow=icmp --source-ranges=10.10.0.0/24 --target-tags=k3s-node
gcloud compute firewall-rules delete allow-internal

Sonuç: 
üç node Ready kaldı, agent-2'deki Pod agent-1'deki web Pod'una wget ile ulaşabildi (trafik 8472/udp'den geçiyor). 
Yan etki: server'dan agent-1'in NodePort'una doğrudan curl https://10.10.0.11:30867 artık timeout veriyor (000, çıkış kodu 28). 
Daha önce allow-internal bunu açıyordu. Pod trafiği zaten VXLAN içinde taşındığı için node'lar arası serbest TCP'ye gerek yok. 
Böylece her kuralın bir gerekçesi var: 6443 agent → server, 8472 Pod ağı, 10250 kubelet (API server → kubelet: logs, exec), icmp debug için.

Soru 2: Egress 80/443'e kısılmış, VM'ler neden isim çözebiliyor?
VM'lerin DNS sunucusu GCP'nin metadata servisi (169.254.169.254). 
Bu adrese giden DNS trafiği VPC firewall'unun egress kurallarına tabi değil, GCP bu trafiğe her zaman izin veriyor. 
Bu yüzden deny-egress-all varken ve 53 hiçbir kuralda yokken isim çözümü çalışıyor.

<h1>7. Case 1: İnternetten erişilebilir, güvenli servis</h1>


<h1>8. Case 2: Katmanlı VM ortamı (prod-vpc)</h1>
