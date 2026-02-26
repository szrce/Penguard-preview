
# PenguardProxy - High-Performance Go Proxy

Bu proje, hem **Transparent Proxy** hem de **Standard Proxy** modlarında çalışabilen, düşük gecikmeli ve yüksek performanslı bir ağ aracıdır. Özellikle şifreli trafik içerisindeki **SNI (Server Name Indication)** bilgilerini ayrıştırarak gelişmiş yönlendirme ve filtreleme yapabilmektedir.

## Öne Çıkan Özellikler

* **Dual Mode:** Hem HTTP/HTTPS Proxy hem de Transparent Proxy (TProxy) desteği.
* **SNI Parsing:** TLS el sıkışma (handshake) paketlerini yakalayarak hedef alan adını (hostname) tespit eder.
* **Kernel Integration:** Linux `iptables`/`nftables` NAT tablolarıyla entegre çalışarak orijinal hedef IP ve port bilgilerini çözer.
* **Go-Native:** Go'nun eşzamanlılık (concurrency) modelini kullanarak binlerce bağlantıyı düşük kaynak tüketimiyle yönetir.


## Teknik Mimari

Proje, ağ trafiğini yakalamak ve işlemek için aşağıdaki katmanları kullanır:

1.  **L4 Dinleme:** `net.ListenTCP` ile gelen bağlantıları kabul eder.
2.  **Orijinal Hedef Tespiti:** Transparent modda, Linux paket filtreleme sisteminden (`SO_ORIGINAL_DST`) yararlanarak paketlerin asıl gitmek istediği IP'yi öğrenir.
3.  **SNI Analizi:** Bağlantı kurulduğunda ilk TLS Client Hello paketini "peek" (dikizleme) yöntemiyle okur ve sertifika doğrulamasına gerek kalmadan hedefi belirler.
4.  **Forwarding:** Trafiği tamponlayarak (buffering) hedef sunucuya asenkron olarak iletir.


Teknik Makaleler ve Arka Plan
Projenin geliştirilme süreci ve karşılaşılan teknik zorlukların çözümü hakkında yazdığım detaylı incelemelere aşağıdan ulaşabilirsiniz:

Go ile Yüksek Performanslı Proxy: [lnkd.in/proxy-goo](https://www.linkedin.com/posts/sezerhuseyin_ger%C3%A7ek-d%C3%BCnya-performans-tespiti-go-proxy-activity-7336325733486620675-8zih?utm_source=share&utm_medium=member_desktop&rcm=ACoAABv7tfQBW-7XMMnCn_hGA143GvXk5c_797o)

Transparent Proxy'de NAT Sonrası IP Kaybı Çözümü: [lnkd.in/proxy-go](https://www.linkedin.com/posts/sezerhuseyin_transparent-tcp-proxyde-nat-sonras%C4%B1-ip-ba%C5%9Fl%C4%B1%C4%9F%C4%B1n%C4%B1n-activity-7386350120679669761-zpUX?utm_source=share&utm_medium=member_desktop&rcm=ACoAABv7tfQBW-7XMMnCn_hGA143GvXk5c_797o)



https://user-images.githubusercontent.com/21127737/232917341-4c55c40a-b7ee-46b3-b1fd-be64cda2864f.mov

