_# Welcome to the Linux-Komutlar wiki!_

pwd  #/home/kullaniciadi.
cd   #cd Photos
cd ..# bir üst dizine gitmek
cd   #direk olarak ana klasöre gitmek
cd-  #bir önceki dizine 

ls   #listeme komutu
ls /home/kullanıcı adı/doc #burdaki dosyaları listeler
ls -R  # alt dizindeki dosları listeler
ls -a  #bütün gizli dosyaları
ls -la #bütün gizli dosyalar
ls -al  #izinleri boyutları sahip gibi detayları gösterir

cat komutu #standart çıktıdaki sdout dosyanın içeriğini gösterir
cat >dosyaadı  yeni dosya oluşturur
cat dosya1 dosya2 > dosya3 iki dosyayı 3.bir dosya olarak birleştirir.
cat dosyadi | tr a-z A-Z >sonuc.txt  #bir dosyayı büyük veya küçük karakterli olarak değiştirmek için

cp ornek.jpg /home/kullaniciadi/Pictures   #komutu ornek.jpg dosyasının Pictures dizininde bir kopyasını oluşturur.

Düzenlecek olanlar
6. mv komutu
Linux komutları listemizdeki sıradaki komut ise mv komutu. Bu komutun ana kullanımı dosyaları taşımaktır ancak dosyaları yeniden adlandırmak için de kullanılabilir.

Bu komutun kullanımı da cp komutuna oldukça benzerdir. Önce mv, daha sonra dosyanın adı ve hedef dizini girmelisiniz. Örneğin: mv dosya.txt /home/kullaniciadi/Documents.

Dosyaları yeniden adlandırmak için gereken söz dizimi ise mv eskiad.ext yeniad.ext

7. mkdir komutu
mkdir komutunu yeni bir dizin oluşturmak için kullanın. Örneğin, mkdir Muzik, Muzik adlı yeni bir dizin oluşturacaktır.

Ekstra mkdir komutları da bulunmaktadır:

Başka bir dizin içinde yeni bir dizin oluşturmak için bu basit Linux komutunu kullanın mkdir Music/Yenidosya
Mevcut iki dizin arasında yeni bir dizin oluşturmak için p seçeneğini kullanın. Örneğin mkdir -p Music/2020/Newfile yeni “2020” dosyasını oluşturacaktır.
8. rmdir komutu
Eğer bir dizin silmeniz gerekirse rmdir komutunu kullanın. Ancak, rmdir sadece boş dizinleri silmenize izin verir.

9. rm komutu
rm komutu ise dizinleri içindekilerle birlikte silmek için kullanılır. Eğer sadece dizini silmek istiyorsanız, rmdir’e bir alternatif olarak rm -r kullanın.

Not: Bu komuta fazlasıyla dikkat edin ve hangi dizinde olduğunuzu kontrol edin. Bu her şeyi silecektir ve geri dönüşü yoktur.

10. touch komutu
touch komutu komut satırı üzerinden yeni boş dosyalar oluşturmanızı izin verir. Örnek olarak Documents dizini altında Web adlı bir HTML dosyası oluşturmak için touch /home/kullaniciadi/Documents/Web.html girin.

11. locate komutu
Bu komutu tıpkı Windows’daki search komutu gibi bir dosyanın konumunu bulmak için kullanabilirsiniz. Üstelik bu komutu onu büyük küçük harf duyarlılığını kaldıracak -i seçeneği ile bu komutla dosyanın adını hatırlamasanız bile arama yapabilirsiniz.

İki ya da ikiden fazla kelime içeren bir dosyayı aramak için yıldız işareti (*) kullanın. Örneğin, locate -i okul*not komutu “okul ve “not” kelimelerini içeren bütün dosyaları büyük veya küçük karakter farketmeksizin arayacaktır.

12. find komutu
locate komutuna benzer olarak find komutu da dosya aramak için kullanılır. Farkı ise komutu belirli bir dizinde dosyalar bulmak için kullanılmasıdır.

Bir örnek olarak /home/ -name notlar.txt komutu notlar.txt adlı bir dosyayı ana dizinde ve alt dizinlerinde aramak için kullanılır.

find komutunun diğer varyasyonlarıysa:

Mevcut dizindeki dosyaları bulmak için find . -name notlar.txt
Dizin aramak için / -type d -name notlar. txt
13. grep komutu
Günlük kullanım için oldukça kullanışlı olan bir başka komutsa grep‘tir. [grep](https://www.hostinger.web.tr/rehberler/linuxda-grep-komutu-nasil-kullanilir/) komutu belirli bir dosyadaki metinde arama yapmak için kullanılır.

Örnek vermek gerekirse, grep mavi notdefteri.txt notdefteri dosyasında mavi kelimesini arayacaktır. Bu kelimeyi içeren kelimeler tam olarak gösterilecektir.

14. sudo komutu
“SuperUser Do” kısaltması olan [bu komut](https://www.hostinger.web.tr/rehberler/linux-sudo-komutu-ve-sudoers-dosyasi/) yönetici veya kök izinlerini gerektiren görevleri yapmanıza izin verir. Ancak, bu komut günlük kullanım için önerilmez çünkü yanlış bir şey yaparsanız hata oluşması oldukça kolaydır.

15. df komutu
Linux komutları listemizde 15. sırada olan df komutunu sistemin disk alanı kullanımını yüzdesel ve KB(kilobayt) olarak öğrenmek için kullanabilirsiniz. Eğer raporu megabayt olarak görmek isterseniz df -m kullanın.

16. du komutu
Eğer bir dosyanın veya dizinin ne kadar alan kapladığını kontrol etmek istiyorsanız du (Disk Usage – Disk Kullanımı) komutunu kullanmalısınız. Ancak, disk kullanımı özeti normal boyut formatı yerine disk blok numalarını gösterecektir. Eğer özeti bayt, kilobayt ve megabayt formunda görmek istiyorsanız komut satırına -h seçeneğini ekleyin.

17. head komutu
head komutu herhangi bir metin dosyasının ilk satırını görüntülemek içni kullanılır. Varsayılan olarak, ilk on satır gösterilecektir ancak bu rakamı istediğiniz gibi değiştirebilirsiniz. Örneğin, eğer ilk beş satırın görüntülenmesini istiyorsanız head -n 5 dosyaadi.ext komutunu girin.

18. tail komutu
Bu komut head komutuna benzer bir fonksiyona sahiptir. İlk satırları göstermek yerine tail komutu bir metin dosyasının son on satırını görüntüleyecektir.

19. diff komutu
difference‘ın kısaltılmışı olan diff komutu iki dosyanın içeriğini satır satır karşılaştırır. Dosyaları analiz ettikten sonra uymayan satırları sonuç olarak verecektir. Programcılar bu komutu programda değişiklik yapmak için sıklıkla bütün kaynak kodunu yeniden yazmak yerine kullanır.

Bu komutun en basit formu diff dosya1.ext dosya2.ext‘dir.

20. [tar](https://www.hostinger.web.tr/rehberler/linux-tar-komutu/) komutu
tar komutu birden fazla dosyayı bir tarball‘a arşivlemek için yaygın olarak kullanılır. tarball, zip formatına benzer bir formattır ancak sıkıştırmak tercihe bağlıdır.

Bu komut mevcut bir arşive yeni dosyalar eklemek, bir arşivin içeriğini listelemek, bir arşivden içerik çıkarmak vb. gibi türlü fonksiyonlara sahip olduğu için oldukça karmaşıktır. Diğer fonksiyonlar hakkında bazı [pratik örneklere](https://www.linuxtechi.com/17-tar-command-examples-in-linux/) göz atarak daha fazla bilgi edinebilirsiniz.

21. chmod komutu
Linux komutları listemizdeki bir başka önemli komut ise chmod‘dur. chmod dosyaların ve dizinlerin okuma, yazma ve çalıştırma izinlerini değiştirmek için kullanılır. Bu komut biraz karmaşık olduğundan doğru şekilde kullanabilmek için [bu rehberi](https://www.computerhope.com/unix/uchmod.htm) (ing) okuyabilirsiniz.

22. chown komutu
Linux’da bütün dosyaların belirli bir sahibi vardır. [chown](https://www.hostinger.web.tr/rehberler/linux-chown-komutu/) komutu bir dosyanın sahipliğini belirli bir kullanıcıya transfer etmek için kullanılır. Örneğin, chown linuxkullanicisi2 dosya.ext linuxkullanicisi2‘yi dosya.ext‘nin sahibi yapacaktır.

23. jobs komutu
jobs komutu bütün işleri durumlarıyla birlikte görüntüleyecektir. Bir iş basitçe kabuk tarafından başlatılmış bir işlemdir.

24. kill komutu
Eğer yanıt vermeyen bir program varsa kill komutunu kullanarak programı elle sonlandırabilirsiniz. Bu komut yanıt vermeyen uygulamaya belirli bir sinyal yollayacak ve uygulamaya kendini sonlandırması için talimat verecektir.

Toplamda kullanabileceğiniz [kırkaltı sinyal](https://linoxide.com/linux-how-to/linux-signals-part-1/) bulunmaktadır ancak genellikle bu iki sinyal kullanılmaktadır:

SIGTERM (15) — bir programının çalışmayı durdurmasını ister ve durumunu kaydetmesi için ona biraz zaman verir. Eğer kill komutunu girerken sinyali belirlemezseniz bu sinyal kullanılacaktır.
SIGKILL (9) — programları zorla hemen sonlandırır. Kaydedilmemiş durumu kaybetmiş olursunuz.
Sinyallari bilmenin dışında ayrıca sonlandırmak istediğiniz programın işlem kimlik numarasını (PID) bilmeniz gerekmektedir. Eğer PID’i bilmiyorsanız ps ux komutunu çalıştırın.

Hangi sinyali kullanacağınızdan ve programın PID’ini bildiğinizden emin olduktan sonra aşağıdaki söz dizimini girin:

kill [sinyal seçeneği] PID.

25. ping komutu
ping komutunu bir sunucuya bağlantınızı kontrol etmek için kullanın. Örneğin, ping google.com komutunu girerek Google’a bağlanıp bağlanamadığınızı öğrenebilir ve yanıt süresini ölçebilirsiniz.

26. wget komutu
Linux komutları oldukça kullanışlıdır. wget komutunun yardımıyla İnternet’ten dosya bile indirebilirsiniz. Bunu yapmak için wget ve daha sonra ise indirmek istediğiniz dosyanın bağlantısını girin.

27. uname komutu
Kısaltılmışı Unix Name olan uname komutu Linux sisteminiz hakkında makine adı, işletim sistemi, çekirdek vb. gibi bilgileri verecektir.

28. top komutu
Windows’daki Görev Yöneticisi’nin bir eşleniği olan top komutu çalışmakta olan programların listesini ve bu programların ne kadar CPU kullandığını gösterecektir. Sistem kaynakları kullanımını izlemek oldukça kullanışlıdır ve özellikle de fazla sistem kaynağı kullanan programları sonlandırabilmeniz için size yardımcı olacaktır.

29. history komutu
Linux’u bir süre kullandıktan sonra her gün yüzlerce komut çalıştırdığınızı fark edeceksiniz. Eğer daha önce girdiğiniz komutları görmek istiyorsanız history komutunu çalıştırabilirsiniz.

30. man komutu
Hangi komutun hangi işleve sahip olduğunu unuttunuz mu? Hiç merak etmeyin. Linux komutları listemizdeki son komut olan man komutunu kullanarak komutları Linux kabuğundan öğrenebilirsiniz. Örneğin, man tail komutunu girmek tail komutunun kullanım talimatını gösterecektir.

31. echo komutu
Bu komut bir dosyaya veri taşımak için kullanılır. Örneğin “Merhaba, benim adım Gökhan” yazısını isim.txt adlı dosyaya eklemek için kullanacağınız komut echo Merhaba, benim adım Gökhan >> isim.txt olacaktır.

32. zip, unzip komutu
Dosyalarını bir zip dosyasına sıkıştırmak için zip komutunu, sıkıştırılmış dosyaları bir zip arşivinden çıkarmak içinse unzip komutunu kullanın.

33. hostname komutu
Eğer host’un veya ağın adını bilmek istiyorsanız hostname komutunu girin. Bu komutun sonuna -I eklemek ağınızın IP adresini görüntüleyecektir.

34. useradd, userdel komutu
Linux çok kullanıcılı bir sistem olduğundan aynı anda birden fazla kişi aynı sistemle aynı anda etkileşime geçebilir. useradd komutu yeni bir kullanıcı eklemek için kullanılırken passwd komutu bir kullanıcı hesabına şifre eklemek için kullanılır. Gökhan adlı yeni bir kullanıcı kişi eklemek için useradd Gökhan komutunu ve bu kullanıcıya şifre eklemek için passwd 123456789 komutunu girin.

Bir kullanıcıyı silmek yeni bir kullanıcı eklemeye oldukça benzerdir. Kullanıcının hesabını silmek için userdel KullaniciAdi söz dizimini girmeniz yeterli olacaktır.

İlave Öneriler ve İpuçları
Eğer terminal çok fazla geçmiş komutlarla dolduysa clear komutunu girerek terminali temizleyin.

Yazdığınızı otomatik olarak tamamlamak için TAB tuşuna basın. Örneğin, eğer Documents yazmak istiyorsanız komutu yazmaya başlayın (cd Docu ile başlayın ve daha sonra ise TAB tuşuna basın) ve terminal gerisini dolduracak ve cd Documents olarak size gösterecektir.

Ctrl+C ve Ctrl+Z ise şu anda çalışan herhangi bir komutu durdurmak için kullanılır. Ctrl+C komutu durduracak ve sonlandıracaktır, Ctrl+Z ise komutu sadece durduracaktır.

Eğer terminali Ctrl+S tuşlarına basarak terminali dondurursanız Ctrl+Q tuşlarına basarak bunu geri alabilirsiniz.

Ctrl+A tuşlarıysa sizi satırın başına alırken Ctrl+E ise sizi sona götürür.

Tek bir komutta birden fazla komutu çalıştırabilirsiniz. Bunun için “;” kullanarak onları ayırın. Örneğin Komut1; Komut2; Komut3. Veya && kullanarak ikinci veya üçüncü komutun sadece bir önceki komut başarılı olursa çalışmasını sağlarsınız.


history -c #komut geçmiş temizleme
rm -r "silinecek dosya, klasör adı"
uname -a #isletim sistemi detaylı
lsb_relase



#genel kodlar
[Yardım Alma Komutları Nelerdir?](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#yardim-alma-komutlari-nelerdir)
[apropos Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#apropos-komutu)
[Whatis Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#whatis-komutu)
[Bilgi Alma Komutları](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#bilgi-alma-komutlari)
[Isb_release -a Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#isb_release-a-komutu)
[cat/etc/*release Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#cat-etc-release-komutu)
[cat/etc/issue Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#cat-etc-issue-komutu)
[uname -a Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#uname-a-komutu)
[Hostname Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#hostname-komutu)
[W Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#w-komutu)
[Who Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#who-komutu)
[Whoami Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#whoami-komutu)
[Uptime Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#uptime-komutu)
[Whereis Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#whereis-komutu)
[Which <Argüman> Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#which-arguman-komutu)
[cat /proc/cpuinfo Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#cat-proc-cpuinfo-komutu)
[cat /proc/meminfo Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#cat-proc-meminfo-komutu)
[Df -h -T Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#df-h-t-komutu)
[Lsblk Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#lsblk-komutu)
[Du -h Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#du-h-komutu)
[vmstat Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#vmstat-komutu)
[Cal Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#cal-komutu)
[Date Komutu](https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/#date-komutu)


Yardım Alma Komutları Nelerdir?
<komut> –help: Terminal’de bir komutu yazdığınızda boşluk bırakıp –help dediğiniz zaman, Linux siz bu yazdığınız komutla ilgili detay almak istediğinizi anlıyor. Bu komuttan sonra hangi parametre ve argümanları ekleyeceğinizi ve bu konu hakkında yardım almak istediğinizi anlıyor.

help<komut>: <komut> –help’in ters varyasyonudur. Bu da o komut hakkında açıklamaları size sunar.

man <komut>: Kılavuz sayfaları olarak tabir edilir ve Manuel Pages (Manuel Sayfalar) anlamına gelir. Bu kılavuzun en güzel yanı ise Linux’un kendi içinde gelmesidir. Ancak 3. Parti yazılımlarda bu komut her zaman işe yaramamaktadır; çünkü bu yardım komutu Linux çekirdeği için tasarlanan ve üretilen bir kılavuzdur. Bu komutun içerisinde bulunan belli başlı özellikler mevcuttur.

Bunlar:

NAME: Komutun ismi ve açıklaması.
SYNOPSIS: Komutun nasıl kullanılacağı.
DESCRIPTION: Komutun işlevi hakkında detaylı bilgi.
EXAMPLES: Kullanımıyla ilgili örnekler.
SEE ALSO: İlgili başlıklar.
/usr/share/man path’i (yolu) altında bulunurlar.

man1: Genel kullanıcı programları hakkında bilgi verir.
man2: Sistem programları hakkında bilgi verir.
man3: Kütüphane fonksiyonları hakkında bilgi verir.
man4: Özel dosyalar hakkında bilgi verir.
man5: Dosya biçimleri hakkında bilgi verir.
man6: Oyunlar ve ekran koruyucular hakkında bilgi verir.
man7: Diğer kategorideki çeşitli komutlar hakkında bilgi verir.
man8: Sistem yönetimi ve bakım hakkında bilgi verir.
apropos<KomutunBirkismi>: Verilen ifadenin geçtiği “man” dosyalarını listeler. Hatırlamadığınız bir komut olduğunda bu komutun bir kısmını “apropos” komutundan sonra yazıp, bu yazdığınız yarım komutun devamında bu ifadenin gösterildiği man dosyasını size gösterir.

Örneğin: ping komutu

#apropos pi

whatis<komut> : Komut hakkında kısa hatırlatıcı bilgi ve hangi man dosyasında bulunduğunu gösterir. Whatis devamına komutu yazdığınızda komut hakkında kısa ve hatırlatıcı bilgi verir.

Joker(Wildcard): Karekter ile kullanılmak istendiğinde -w parametresi eklenmelidir.

Örneğin; whatis -w <Komutun Bir Kısmı> * gibi. (Burada dikkat etmemiz gereken şey whatis’in devamında komut değil, komutun bir kısmını yazmamızdır.)

Peki * (Yıldız) ifadesi burada ne işe yarıyor?

whatis -w <Komutun Bir Kısmı> * yazdığınızda sonda bulunan <Komutun Bir Kısmı > yazan ismi geçen ve veri tabanında olan bir pin yazdıktan sonra yıldıza basarsanız, pin ile başlayan veritabanında bulunan tüm dosyaları tüm yardım alma komutlarını size man dosyaların içerisinde geçen pin karakterlerinin hepsini listeler.

Şimdi bunu örneklerle açıklayalım:

Bakınız:



Ping –help yazdığımızda bize ping ile ilgili yapabileceğimiz ve kullanabileceğimiz bir çok parametre sunmaktadır. Daha önce bahsettiğimiz gibi –help parametresi komutlar hakkında bilgi almamızı sağlayan bir yardımcıdır. 

Şimdi, <komut> –help:’in tam tersi olan help<komut>: parametresini deneyelim


$help ping

Bakın bu komutu girdiğimiz anda aşağıda bir hata mesajı gösterdi.

-bash: help: no help topics match `ping’.  Try `help help’ or `man -k ping’ or `info ping’.

Hata mesajının bize anlatmak istediği şey şudur: “Help ping ile ilgili herhangi bir eşleşme görülmemiştir.” Komutu “help ping” şeklinde değil “help help ping” şeklinde deneyiniz ya da man -k komutu ve parametresi ile man dosyalarına erişip doğru komut adına inceleme yapınız.

Bu hata mesajını vermesinin sebebi ise kullandığınız Debian dağıtımına göre parametlerin değişiklik göstermesidir.

İlgili uyarıdan sonra bize belirttiği:

$help help ping

Komutunu yazarak, ping komutu hakkında istediğimiz yardım parametrelerini görmekteyiz.

Şimdi ise man dosyalarını inceleyelim.

$man ping yazdığımızda:








Görüldüğü üzere ping hakkında sayfalarca detay çıktısı vermektedir. Buradaki bilgilerle ping hakkındaki tüm detayları öğrenmeniz mümkündür.

apropos Komutu
$apropos tracer


Yazdığımızda altta çıkan sonuçlarda yarım kalan komutun yani tracer’ı tamamlayıcı komutları göstermektedir.

Whatis Komutu

Yazdığımızda altta çıkan çıktı da, Ping’in ne işe yaradığını açıklar nitelikle bir yazı bizi karşılamaktadır. Ancak öncelikle değineceğim ayrıntı ping(8)’in ne olduğudur.

Ping’in yanında parantez içerisinde bulunan (8) ifadesi bu açıklamanın man 8 içerisinde bulunduğunu belirtmektedir. Yanında bulunan açıklaması ise, Ağ cihazlarına ICMP ile ECHO_REQUEST paketi göndereceğinizi açıklar.

ICMP: Ping komutunun protokolüdür ve herhangi bir TCP-UDP protokolüne bağlı değildir. ICMP kendi başına bir protokol olup herhangi bir port numarası bulunmamaktadır.

ECHO_REQUEST: Bir sorgu talebi anlamına gelen yazılım dili ile isimlendirilen bir ibaredir.

Bilgi Alma Komutları
Bilgi alma komutları yardım alma komutlarından farklıdır. Buradaki fark, yardım alma komutlarında, komutların nerede nasıl kullanılacağı hakkında komutlar varken, Bilgi Alma komutlarında, komutların ne ile ilgili bilgi verdiği hususu yer alır.

Isb_release -a: Kullanılan Linux dağıtımı (distro’su) hakkında ayrıntılı bilgi verir.

cat/etc/*release: Kullanılan Linux dağıtımı (distro’su) hakkında daha da ayrıntılı bilgiler verir.

Distro: Distributions-Dağıtım anlamına gelen Linux dağıtımlarını belirten bir ifadedir.

cat/etc/issue: Kullanılan Linux dağıtımının adını ve hakkında basit bilgileri gösterir.

uname -a: Kullanılan Linux dağıtımının çekirdek (kernel) adını ve versiyonu hakkında bilgi verir. “-a” burada “all” anlamına gelir ve eğer daha ayrıntısız bilgi almak istiyorsanız, “-n, -m, -r” parametreleriyle daha ayrıntısız bilgi alınabilir. Uname aslında “Adın ve hakkındaki versiyon bilgilerin nedir?” demek gibi bir soruyu komutla soruyoruz.

hostname: Bilgisayar adını (hostname’i) verir.

w: w komutu, aktif kullanıcı, oturum açma (login) saati ve son açtığı uygulama bilgisi verir. En kapsamlı bilgileri verir.

who: who komutu, aktif kullanıcı ve login saatini verir. W komutuna nazaran daha az kapsamlı bilgileri bize verir.

whoami: whoami komutu, aktif kullanıcı bilgisi verir. “-b ve -r” parametleriyle de kullanılır. W ve Who komutuna nazaran en az kapsamlı bilgileri bize verir.

uptime: Sistemin yüklendiğinden itibaren ne kadar saat açık kaldığını gösterir. Bu genelde karıştırılan bir komuttur. Sistemin boot olduğu saat diye anlayan login olma saati ile karıştıranlar vardır. Ancak bunların hiçbiri değil; bu komutun bize verdiği zaman çıktısı, işletim sisteminin kurulduğu andan itibaren ne kadar açık kaldığını işletim sistemi kurulduğundan beri ne kadar kullanıldığıyla ilgili zamanı bizim görmemizi sağlayan bir komuttur. Kapalı kaldığı süreleri dışlar ve açık kaldığı süreleri bize verir.

whereis<argüman>: İlgili komut, dosya veya klasörün path’ini (yolunu) ve man dosyasının yerini gösterir. Kaç numaralı man dosyasında olduğunu bize gösterir ve “-b,-m ve-s” paremetreleriyle de zenginleştirilerek kullanılabilir.

which<argüman>: Komutların yerini gösterir.

cat/proc/cpuinfo: CPU hakkında detaylı bilgi verir.

cat/proc/meminfo: RAM hakkında detaylı bilgi verir.

df -h -T ve Isblk: Fiziksel ve mantıksal disk kullanımı ve dosya sistemi hakkında bilgi verir.

-h parametresi:

Human Readable: İnsan tarafından okunabilir bir ortam veya insan tarafından okunabilir format anlamına gelmektedir. İnsanlar tarafından doğal olarak okunabilen herhangi bir veri veya bilginin kodlanmasıdır. Makine hesaplamalarında insan tarafından okunabilen veriler, ikili veri yerine genellikle ASCII veya Unicode metin olarak kodlanır. Bunun sebebi makine dili bit cinsinden olduğu için insan okumasına birazda olsa yabancıdır. -h parametresi bize verilen çıktının bizim okuyabileceğimiz bir hal almasını sağlamaktadır.

-T parametresi ise:

Type: Tip anlamına gelmekte olup, bize dosya sisteminin tipi hakkında bilgi verir.

En yaygın ve en doğru kullanılan komut df -h -T’dir.

du -h: Komutun çalıştığı mevcut klasör ve altındaki klasörün dosya boyutları hakkında bilgi verir.

vmstat: Sistemin sanal bellek (virtual memory)’in anlık performansı hakkında genel bilgi verir. Vm (Virtual Memory) Stat ise Status’ten gelmektedir.

cal: Calendar (takvim) anlamındadır. Bulunduğumuz ayın takvimini görüntüler.

date: Tarih, saat ve dilimini verir.

Bu komutların kullanım amacı, her yerde ve her alanda masaüstü bir dağıtım kullanmayacak olmanızdandır. Bazı zamanlarda veya şartlarda bir grafik arayüzü olmadan işlem yapmanız gerekecektir ve bu komut ekranı üzerinde kullandığınız dağıtım hakkında bilgi almak adına bu komutları kullanmanız gerekir.

Şimdi çalışma yaptığımız bir Debian Dağıtımı olan Ubuntu Masaüstü’müze SSH üzerinden bağlantı sağlayarak, tamamen grafik görüntüsünden bağımsız bir görüntü elde edip komutlarımızın bize sağladığı o muhteşem bilgileri birlikte görelim.

Isb_release -a Komutu

Evet, komutu yazdığımızda:

Distributor ID: Distributor ID’si yani kimliğinin Ubuntu olduğu bilgisi veriliyor.
Description: Ubuntu 20.04.5 LTS : Açıklamada ise, Ubuntu 20.04.5 LTS olduğu bilgisi veriliyor.
Release: 20.04 : Versiyon bilgisi veriliyor.
Codename: focal : Takma ad bilgisi veriliyor.
cat/etc/*release Komutu

Burada ise daha ayrıntılı bilgi sağlamaktadır.

DISTRIB_ID= Ubuntu
DISTRIB_RELEASE= 20.04
DISTRIB_CODENAME= focal
DISTRIB_DESCRIPTION= “Ubuntu 20.04.5 LTS”
NAME= “Ubuntu”
VERSION= “20.04.5 LTS (Focal Fossa)”
ID=ubuntu
ID_LIKE= debian
PRETTY_NAME= “Ubuntu 20.04.5 LTS”
VERSION_ID= “20.04”
HOME_URL= “https://www.ubuntu.com/”
SUPPORT_URL= “https://help.ubuntu.com/”
BUG_REPORT_URL= “https://bugs.launchpad.net/ubuntu/”
PRIVACY_POLICY_URL= “https://www.ubuntu.com/legal/terms-and-policies/privacy-policy”
VERSION_CODENAME= focal
UBUNTU_CODENAME= focal
cat/etc/issue Komutu

Kullanılan Linux Dağıtımının ismini bize göstermektedir.

uname -a Komutu

Tüm isim bilgisini bize göstermektedir.

–Help kullanarak uname içerisinde bulunan yardım parametrelerinde hangi bilgilerin elde edeceğimize bir bakalım:


-a, –all : Tüm bilgileri verir; -p ve -i  bilinmiyorsa atlanır.
  -s, –kernel-name : Çekirdek isminin çıktısını verir.
  -n, –nodename : Dağıtımın kurulmuş olduğu cihazın ismini gösterir.
  -r,  –kernel-release : Çekirdeğin yazılımsal olarak derleniş sürümünü gösterir.
  -v, –kernel-version : Çekirdeğin sürümünü gösterir.
  -m, –machine : Makinenin üzerindeki mimariyi gösterir.
  -p, –processor : İşlemci tipini gösterir.
  -i,   –hardware-platform : Üzerinde bulunduğu donanım platformunu gösterir.
  -o, –operating-system : İşletim sistemini gösterir.
–help : Yardım bilgisini gösterir ve çıkış yapar.
       –version : Sürüm bilgisini gösterir ve çıkış yapar.
Bu parametreler doğrultusunda ihtiyacımıza göre ayrıntılı olarak kullandığımız dağıtımdan bilgi çekebiliriz. Bu sayede bir çok  noktada bir önceki konumuz olan Yardım Alma Komutlarınında burada da kullanılacağını görmüş olduk.

Hostname Komutu

Yazdığımızda kullandığımız cihazın tam ismini bize gösterir.

W Komutu

Yazdığımızda burada aytıntılı bir biçimde login olan kullanıcı bilgilerini bize gösterdi. Burada dikkat edilmesi gereken konu TTY’dir.

TTY: Terminal anlamına gelmektedir. Yani terminal üzerinde işlem yapan terminal’e bağlanan kullanıcıları göstermektedir. Bu eskiden console olarak da yazabiliyordu; ancak bu terminal ile karıştırılmamalı. Çünkü console, bir cihaza fiziksel bir şekilde bir kablo aracılığı ile bağlı olduğumuzu belirtir; ancak, terminal fiziksel olarak bağlı olmasak bile internet üzerinden cihaza terminal yardımı yani bir uygulama ile bağlandığımız anlamına gelir.

USER     TTY    FROM       LOGIN@   IDLE   JCPU   PCPU  WHAT

mert     :0       :0               18:37       ?xdm?  4:04    0.00s   /usr/lib/gdm3/gdm-x-session –run-script env GNOME_SHELL_SESSION_MODE=

mert     pts/1                      03:44    1.00s  0.07s  0.00s w

User: Hangi user’ın terminale bağlı olduğunu gösterir.

TTY: Bağlantının Terminal olduğunu belirtir.

From: Nereden bağlı olduğunu gösterir. Bu IP veya fiziksel bir kablo da olabilir.

Login@: Terminal’e, consol’a veya bağlantı türümüz her ne ise ne kadar süredir bağlı olduğumuzu gösterir.

IDLE: Ne kadar süre bağlantı türünde boşta kaldığımızı gösterir.

JCPU ve PCPU: Ortama CPU durumlarının bize gösterir.

WHAT: Son olarak dağıtım içerisinde hangi dizinde hangi uygulamayı açıp işlem yaptığımızı veya hangi dizine bağlandığımızı gösterir. Yani son faaliyeti burada belirtir.

Who Komutu

Yazıldığında “mert” kullanıcısı ile bağlı olduğumu terminal ile girdiğimi ve giriş tarihim ile süremi belirtiyor.

Whoami Komutu

Yazıldığında direkt olarak bağlı olduğum kullanıcıyı belirtiyor.

Bu nerede işinize yarar? Her zaman böyle işlem yaptığınız kullanıcıyı bilemezsiniz; bu yüzden uzaktan bağlanarak üzerinde işlem yaptığınız kullanıcıyı öğrenmek adına bu komut size hangi kullanıcı ile işlem yaptığınızı gösterir.

Uptime Komutu

Bu işletim sistemi 4 saat 45 dakika 54 saniyedir kullanılan bir işletim sistemi olup, bu işletim sistemini 2 kullanıcının kullandığını bize gösterir.

Whereis Komutu

Hangi “man” dosyasında bulunduğunu size gösterir. Çıktıya göre ping aracı /usr/bin/ping içerisinde çalışıyor olup /usr/share/man/man8/ping.8.gz dosyasının içerisinde olduğunu belirtir.

Which <Argüman> Komutu

Yazdığımızda yerleşik komutların nerede olduğunu bize gösterdi.

cat /proc/cpuinfo Komutu

Aslında bir dosya okuma komutudur ama Bilgi Alma komutlarında da dosyalardan bilgi almamız adına kullanılmaktadır. Yukarıda gördüğünüz üzere CPU hakkında oldukça detaylı bilgi vermektedir.

cat /proc/meminfo Komutu

Ram ile ilgili detaylı bilgi göstermektedir.

Df -h -T Komutu

FileSystem: Dosya sisteminin ne olduğum hakkında bilgi verir

Type: Dosya sisteminin tipi hakkında bilgi verir.

Size: Dosya sisteminin tüm alanını gösterir.

Used: Dosya sisteminde halihazırda kullanılan dosyaların alanlarını gösterir.

Available: Dosya sisteminde dosya yazılması adına müsait olan alanları gösterir.

Use%: Dosya sisteminde kullanılan alanları yüzdelik olarak gösterir.

Mounted on: Dosya sistemine bağlı olan bölmeleri gösterir.

Lsblk Komutu

Fiziksel ve mantıksal olarak bağlı olan bölmeleri bize gösterir.

Du -h Komutu

Bulunduğumuz klasörü ve onun altındaki klasörlerin kapladığı alanları gösterir.

vmstat Komutu

Sistemin o an ki anlık performansıyla ilgili bilgiler vermektedir. Buraya baktığımızda sırasıyla Procs, Memory, Swap, IO, System ve CPU başlıklı başlıklar mevcuttur. Bu başlıkların açıklamaları aşağıdaki gibidir:

Procs: Process yani işlemlerdeki süreçleri bize aktarır. “r” çalışma zamanı için çalıştırılabilen CPU döngülerinin tetiklenmesini bekleyen işlem sayısını belirtir. “b” kesintisiz bir şekilde uykudaki süreç sayısını belirtir. İşlem uyumuyor ve ilgili eylemi tamamlayana kadar asla durdurulamıyor. Bu genellikle bazı kaynak işlemlerinin serbest kalmasını bekleyen bir aygıt sürücüsüdür.

Memory – Hafıza:

Swpd: Anlık kullanılan bellek miktarını gösterir.

Free: Kullanılmayan ve kullanıma açık bellek miktarını gösterir.

Buff: Arabellek olarak kullanılan bellek alanının miktarını gösterir.

Cache: Önbellekte kullanılan bellek alanının miktarını gösterir.

Swap – Takas:

Si: Sanal bellek içerisinde değiştirilen takas alanını gösterir. Bu genel olarak RAM-Memory’de bulunan bellek miktarının yetmemesi üzerine, diskimizde RAM’de destek vermesi için oluşturduğumuz bir alanın bellek miktarını gösterir.

So: Sanal bellek içerisinden diske yani swap alanına aktarılan bellek miktarıdır.

IO

bi: Bir blok cihazdan alınan bitlerdir. Sanal belleği tekrar RAM’e değiştirmek için kullanılan veri bloklarının sayısıdır.

bo: Bir blok cihazına gönderilen bitler. Sanal belleği RAM’den takas alanına geçirmek için kullanılan veri bloklarının sayısı.

Sistem

in: Saat bazında saniyede kaç kesinti olduğunu gösterir.

cs: Saniyedeki bağlam anahtarı geçişlerinin sayısını gösterir. Bağlam anahtarı geçişi, çekirdek sistem modu işlemesinden kullanıcı modu işlemesine geçtiğinde gerçekleşir.

İşlemci

Bu değerlerin tümü toplam CPU süresinin yüzdeleridir.

us: Çekirdek olmayan kod çalıştırmak için harcanan zaman. Yani, kullanıcı zaman işlemede ve güzel zaman işlemede ne kadar zaman harcanır, onu belirtir.

sy: Çekirdek kodunu çalıştırmak için geçen süreyi gösterir.

id: Boşta geçen süreyi gösterir.

wa: Girdi veya çıktı beklerken geçen süreyi gösterir.

st: Sanal bir makineden çalınan zamanı belirtir. Bu, sanal bir makinenin geri gelip bu sanal makineye katılmadan önce hiper yöneticinin diğer sanal makinelere hizmet vermesini beklemesi gereken zamandır.

Ek Bilgi: vmstat yanına saniye cinsinden bir değer eklenir ve o saniye cinsi süresi her geçtiğinde, ekrana sistemin o an ki performansını gösterir.

$vmstat 2

Yani 2 saniyede bir anlık performansı gösterir.

Ekrandaki gösterilen tabloyu durdurmak için Ctrl+s komutu devam ettirmek için Ctrl+q komutu kullanılır.

Cal Komutu

Yazdığımızda takvim bazında hangi tarihte olduğumuzu bize gösterir. Cal komutunda sadece şu anki tarihinizi görmeniz dışında, belirli bir sene içerisindeki ay ve günleri de görmeniz mümkündür.

Örneğin: $cal 1994 yazdığımızda:


Görüldüğü üzere 1994’te ayların günlerini bize göstermektedir.

Date Komutu

Yazdığımızda bize tarih, saat ve saat diliminin cinsini gösterir.

Date komutunun kullanım amacı özellikle bir Active Directory yapısındaysanız ve sunucunu kullanılara ev sahjipliği yapıyorsa, buradaki tarih ve saatin kullanıcılar ile senkronize olması gerekiyor. Aksi takdirde kullanıcılar kendi oturumlarına bağlanamazlar; çünkü saat olarak ikiside farklı olduğumuz için Active Directory bunun farklı bir yerdeki saldırgan olarak algılayarak, onun oturum açma isteğini engeller.

Sağladığımız bu bilgilerin kendi sunucularınızda deneyip uzmanlığınıza katkı sağlayabilirsiniz. Ayrıca, üstün donanımlara sahip sanal ve dedicated sunucuları natro.com’u ziyaret ederek inceleyebilirsiniz.

[Paylaş](https://www.facebook.com/sharer.php?u=https://www.natro.com/blog/en-cok-kullanilan-linux-komutlari/)


