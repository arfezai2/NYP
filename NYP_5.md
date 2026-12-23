NESNEYE YÖNELİK PROGRAMLAMA
10. Metot Aşırı Yükleme
10. Metot Aşırı Yükleme



Özlü Söz
Debug sırasında, acemiler hata giderici kod eklerler; uzmanlar ise kusurlu olan kodu çıkarırlar.

- Richard Pattis




Kazanımlar
Metot Nedir ­? Metot Bildirimi ve Çağrısı nasıl yapılır öğrenir.
Metot Aşırı Yükleme (Method Overloading) hakkında bilgi sahibi olur.
Metot Geçersiz Kılma (Method Overriding) nedir öğrenir.
Değişken sayıda parametre alabilen metotları öğrenir.
Özyinelemeli (Recursive) Metotlar hakkında bilgi edinir.

Birlikte Düşünelim
C#’ta metot bildirimi ve çağrısı nasıl yapılır? Değer ve Referans türü parametreler nasıl kullanılır?
Metotların temel özellikleri nelerdir?
Metot Aşırı Yükleme ve Metot Geçersiz kılma nedir? Temelinde Nesneye Yönelik Programlamanın hangi kavramları yatmaktadır?
Metotlar değişken sayıda parametre alabilirler mi?
Özyinelemeli Metotların çalışma mantığı nasıldır?



Başlamadan Önce
Bu bölümde metotların C#’ta nasıl tanımlanıp, çağrıldığı, temel özellikleri ve aldıkları parametre türlerine göre nasıl sonuçlar üretecekleri konularına değinilecek olup nesneye yönelik programlama kavramlarını temel alan özelliklerinin neler olduğu ve nasıl uygulandığı örnek kodlarla açıklanacaktır.

Bir metot, belirli bir işlemi gerçekleştiren ve tekrar tekrar kullanılabilen bir kod parçasıdır. Metotlar, kodun modüler hale getirilmesine ve kod tekrarının önlenmesine yardımcı olmanın yanında bir işlevi gerçekleştiren algoritmaya sahip olabilir ve parametreler aracılığıyla dışarıdan veri alabilirler.

C# dilinde, metotlar farklı sayıda parametreleri kabul edebilir. Ancak bazen, metoda kaç parametre geçileceği önceden bilinmeyebilir veya belirli sayıda parametreye sahip olmak yerine değişken sayıda parametreleri işlemek daha uygun olabilir.

C# dilinde, aynı isimde birden çok metot tanımlayarak, metotların farklı türdeki parametreleri kabul etmesi sağlanır. Böylece, aynı işlev adıyla farklı durumlara uygun metotlar tanımlanabilir. Bu durum nesneye yönelik programlamanın temel kavramlarından biri olan çok biçimliliğe dayanmaktadır.

Nesne yönelik programlamada bir diğer önemli kavram olan metot geçersiz kılma ise türetilmiş sınıfların temel sınıfta tanımlanan metotları kendi ihtiyaçlarına uygun şekilde değiştirmesini sağlar. Türetilmiş sınıflar, temel sınıftan gelen metotları, aynı imzayla (ad, parametreler ve geri dönüş değeri) geçersiz kılarlar ve kendi işlevselliğini uygularlar. Bu sayede, aynı metot çağrısı, nesnenin gerçek türüne göre farklı davranışlar sergileme yeteneğine sahip olurlar.



10.1. Metotlar
Metotlar, belirli bir işi gerçekleştiren kod bloklarının bir araya getirilmesiyle oluşturulan yapılar olup kodun tekrar kullanılabilirliğini artırmak ve kodu modüler hale getirmek için kullanılırlar. Prosedürel dillerde fonksiyon adı verilen yapılar nesneye yönelik temelli programlama dillerinde metot olarak isimlendirilir.

Her C# programı en az bir metoda sahiptir, o da Main metodudur. Program bu metottan çalışmaya başlar. Programın tüm kodlarını bu ana metot içine yazmak okunabilirlik ve temiz kod yazma ilkesine aykırıdır.

Bir başka tanımla programın herhangi bir yerinde kullanmak üzere belirli bir işi yerine getirmek amacıyla tasarlanmış alt programlara metot denir. Metotlar tek başlarına çalıştırılabilen yapılar değildir. Metot, metodu çağıran ana program için faydalı işler yapar.

10.1.1. Metot Bildirimi
Bir metodun çağrılırken aldığı bilgilere parametre (argüman), kendisini çağıran fonksiyona döndürdüğü bilgiye ise geri dönüş değeri (return value) adı verilir.

C#’ta bildirilen bütün metotlar mutlaka bir sınıfın içinde olmalıdır. Bir sınıfın üyesi olmayan metotlar bildirilemez. Metotları tanımlarken kullanılan bildirim şu şekildedir:

[erişim belirteçleri] <dönüş değeri> metot ismi (parametre listesi)

{

// Metot gövdesi (metodun işlevini gerçekleştiren kodlar)

}

Erişim Belirteçleri (Access Modifier): Değişkenlerde olduğu gibi metotlarda da erişim düzeyini belirler. C# dilinde en yaygın kullanılan erişim belirteçleri şunlardır: public, private, protected, internal ve protected internal. Bu belirleyiciler, metotların başka sınıflar tarafından nasıl erişilebileceğini kontrol eder.

Geri Dönüş Türü (Return Type): Metodun hangi türde bir değer döndüreceğini belirtir. Eğer metot herhangi bir değer döndürmeyecekse void kullanılır. Aksi takdirde, döneceği değer türünü belirtmek gerekir.

Metot Adı: Metoda verilen isimdir, bu isimle metoda erişilir ve çağrılır.

Parametreler: Metot çağrılırken gönderilen değerlerin tür ve isimlerini belirtir. Metot, bu parametreleri kullanarak işlemlerini gerçekleştirir.

 

Yukarıdaki örnekte, Topla adında bir metot tanımlanmıştır. Metot, iki tamsayı parametre alır (sayi1 ve sayi2) ve bu sayıların toplamını hesaplayarak bir tamsayı değeri döndürür.

Void Metotlar

Eğer metot bir değer döndürmeyecekse, geri dönüş türü olarak void kullanılır. Bu tür metotlar sadece bir işlem yaparlar ve bir değer döndürmezler. Örneğin:

10.1.2. Metot Çağrısı
Tanımlanan bir metot aynı sınıf içinde başka bir yerden çağırılırken aşağıdaki gibi doğrudan Metot çağrısı yapıp çalıştırabilir.

 

Yukarıdaki örnekte, Topla() metodu 5 ve 3 değerleri ile SonucuYaz() metodu içinden çağrılmıştır. Her iki metot da Metotlar sınıfı içinde olduğundan doğrudan metot adı yazıp çağırma işlemi yapılabilmiştir. Sonuç olarak, sonuc değişkenine 8 değeri atanacak ve ekrana yazılacaktır.

Eğer metot tanımlı olduğu sınıf dışında başka bir sınıf içinden çağırılacaksa o zaman önce o sınıftan bir nesne türetilmeli ve o nesne üzerinden metoda erişim sağlanmalıdır.

Static olarak tanımlanan metotlara erişmek için metodun içinde bulunduğu sınıf türünden bir nesne yaratmaya gerek yoktur. Sadece metodun adını yazarak erişilebilir.

 

10.1.3. Metotların Temel Özellikleri
Metotlar isimlendirilirken de değişken isimlendirmede uyulması gereken kurallara uyulmalıdır. Ayrıca her C# programında en az bir metodun olduğunu ve Main() adı verilen bu mtodun programının çalışmaya başladığı metot olduğunu belirtmiştik. O nedenle C# programında Main() ismini vereceğimiz ikinci bir metot tanımlanamaz.
Eğer bir metot geriye değer döndürmeyecekse “void metot” olarak tanımlanır. Eğer giriş parametresi yoksa parametrelerin yazıldığı parantez içi boş bırakılır.
3. Geri dönüş değeri olmayan metotlarda (void ile belirtilmiş) return anahtar sözcüğünün yanında herhangi bir ifade olmadan kullanılabilir.

“return” anahtar sözcüğü ile geri değer döndürürken de türlerin uyumlu olmasına dikkat edilmelidir.
Metotlara parametre gönderirken tür dönüşümü kurallarına uyulmalıdır, uygun türler kullanılmalıdır.
 

Aşağıdaki hata üretilecektir.

Metot çağırırken parametreler eksiksiz girilmelidir. Eksik parametreli metot çağrıları geçersizdir.
Değer döndürmeyen metotların bir değermiş gibi kullanılması yasaktır.
Metotlar değer döndürmeyebileceği gibi, parametre de almayabilirler.
 

Bir metot içerisinde başka bir metot bildirilemez.
Metot parametre parantezindeki değişkenlerin türlerinin tek tek belirtilmesi gerekir. ‘,’ ile ortak tür bildirimi yapılamaz.
Metot parametrelerinin metot içerisinde tanımlanması geçersizdir.
staticislem(int a, b) {

int b; // hata mesajı verecektir

return (a + b);

}

12. Metotlar içinde tanımlanan değişkenler programın başından sonuna kadar bellekte tutulmazlar. Bu değişkenler, programın akışı metoda geldiğinde tanımlanır. Metodun işlevi bittiğinde ise bellekten silinirler. Programın akışı tekrar metoda geldiğinde değişkenler yeniden tanımlanır ve sonunda yine bellekten silinir. Bu tür değişkenlere otomatik ömürlü nesneler denir.

10.1.4. Değer Ve Referans Parametreleri
C#'ta metotlara parametre gönderiminde değer ya da referans veri göndermek farklı sonuçlar üretir.

Değer Türden Parametreler:

Bir metoda değer türden bir değişken parametre olarak gönderildiğinde, parametrenin kendisi metoda kopyalanır ve değişiklikler sadece kopyalanan değer üzerinde gerçekleşir.

Örnek olarak , aşağıdaki C# kodunu inceleyelim:

Yukarıdaki program çalıştırıldığında aşağıdaki ekran çıktısını üretir:

 

Görüldüğü gibi, DegeriDuzenle metoduna geçirilen değer türünden değişken metoda kopyalandı ve orada değiştirildi. Orijinal değer türünden değişkeni değişiklikten etkilenmedi.

Referans Türden Parametreler:

Referans türden parametreler, verilerin bellek adreslerini (referanslarını) taşıyan türlerdir. Bu türler, genellikle sınıflar ve dizilerdir. Bir metoda referans türden bir parametre gönderildiğinde, parametre olarak gönderilen verinin bellek adresi aktarılır ve aslında veri aynı bellek alanını paylaşır. Bu nedenle, metot içinde yapılan değişiklikler, verinin orijinal değerinde de değişikliklere yol açar.

Örnek olarak, aşağıdaki C# kodunu inceleyelim:

Program çalıştırıldığında aşağıdaki ekran çıktısını üretir.

 

IsmiDegistir metodu, p adlı Person sınıfının nesnesini parametre olarak aldı ve bu nesnenin adını değiştirdi. p nesnesi aslında bellek adresini taşıyan bir referans olduğu için, metodun içinde yapılan değişiklikler orijinal nesneyi doğrudan etkiledi.

Bu iki örnek ışığında özetleyecek olursak, C#'ta değer türden parametreler, metoda kopyalanarak geçirilir ve metot içinde yapılan değişiklik orijinal değeri etkilemez. Referans türden parametreler ise bellek adreslerini geçirir ve metot içinde değiştirildiğinde orijinal veriyi etkileyebilir.

Bazı durumlarda değer tiplerinin metoda referans tip olarak aktarılması istenebilir. Bunun için “ref” ve “out” anahtar sözcükleri kullanılır ve metot içinde yapılan değişikliklerin orijinal değişkeni etkilemesi sağlanır.

1. ref Anahtar Kelimesi:

ref anahtar kelimesi, hem değer türden hem de referans türden parametreler için kullanılabilir. Bu anahtar kelime, bir metoda geçirilen değişkenin bellek adresini (referansını) aktararak, metot içinde yapılan değişikliklerin orijinal değişkeni etkilemesine olanak tanır. Metoda ref anahtar kelimesi ile geçirilen parametre hem metot içinde hem de metodu çağıran yerde aynı bellek alanını işaret eder.

ref Kullanımı Değer Türünden Örnek:

ModifyValue metodu, ref anahtar kelimesi ile value değişkenini aldı. Bu sayede, metot içinde yapılan değişiklikler value değişkenini de etkiledi.

 

2. out Anahtar Kelimesi:

out anahtar kelimesi de ref gibi çalışır, ancak out parametreleri metot içinde mutlaka değer atanmalıdır. Bu nedenle, out parametreleri metot içinde değiştirilmeli ve değiştirilen değer metottan döndüğünde kullanılmalıdır. out anahtar kelimesi, metot içinde ilk değer atanmadan kullanılabilir ve metottan çıktığında değeri taşır.

out Kullanımı Referans Türünden Örnek:

Ekran çıktısı :

 

KisiOlustur metodu, out anahtar kelimesi ile p adlı Person nesnesini aldı ve bu nesneye yeni bir kişi oluşturarak değer atadı. Bu sayede, metottan dönen p nesnesi, metot içinde oluşturulan Person nesnesini referans alır.

ref ve out anahtar kelimeleri, ihtiyaca göre değer türden ve referans türden parametreleri metotlara geçirmek ve metot içinde yapılan değişiklikleri orijinal değişkeni etkilemek için güçlü araçlar sağlar. Ancak, bu tür parametreleri dikkatli bir şekilde kullanmak önemlidir, çünkü yanlış kullanıldığında programda hatalara neden olabilir.

10.2. Metot Aşırı Yükleme (Method Overloading)
C#'ta metot aşırı yükleme (method overloading), aynı isme sahip farklı parametrelerle tanımlanan birden fazla metodu ifade eder. Bu sayede, aynı işlemi yapmak isteyen ancak farklı veri türleri veya parametrelerle çalışan fonksiyonları aynı isim altında gruplayabilirsiniz. Bu, kodun daha modüler, anlaşılır ve esnek olmasını sağlar.

Method overloading'in ana özelliği, farklı metotlar için aynı ismin kullanılabilmesi ve C# dilinin bu metotları çağırırken hangi metodun çalıştırılacağını otomatik olarak belirleyebilmesidir. Bunun için C# derleyicisi, metod çağrısındaki argümanların sayısını, sırasını ve veri tiplerini kullanarak hangi metodun çağrılacağına karar verir.

Method overloading'in ana avantajları şunlardır:

Kodun Okunabilirliği: Birden fazla metot aynı işlemi yaparken aynı ismi kullanarak, kodun daha okunabilir ve anlaşılır olmasını sağlar. Bu, geliştiricilerin kodu takip etmeyi kolaylaştırır.

Kodun Tekrar Kullanılabilirliği: Aynı işlemi yapan ancak farklı parametreleri alan metotlar, farklı senaryolarda tekrar kullanılabilir ve işlevsel çeşitlilik sağlar.

Esneklik: Farklı veri türleri veya parametrelerle çalışan aynı isme sahip metotlar, metodun çağrılacağı yerde hangi metodun kullanılacağına derleme zamanında karar verilir. Bu, geliştiricilere kodlarını daha esnek ve ölçeklenebilir hale getirir.

Aşırı yükleme için temel kural şudur; Aynı sınıf içinde, metotların isimleri aynı olmalı, ancak parametre listeleri (parametre sayısı ve türü) farklı olmalıdır. Metodun geri dönüş değeri ayırt edici özellik sayılmaz bu nedenle sadece geri dönüş değer türünü değiştirerek aşırı yükleme yapılamaz.

Örnek olarak, basit bir hesap makinesi sınıfını düşünelim ve bu sınıfta toplama işlemini aşırı yükleyelim:

 

Yukarıdaki örnekte, aynı isimli "Topla" metodu, farklı parametrelerle üç kez aşırı yüklendi. İlk iki metot, iki sayıyı toplamak için farklı veri tiplerini kullanırken, üçüncü metot üç tane integer sayıyı toplar. Ekran çıktısı aşağıdaki gibi olacaktır.

Metot aşırı yükleme, belirli bir işlemi gerçekleştiren metotları, işlemi yapacak veri türlerine ve parametrelere göre gruplandırmamıza olanak tanır. Bu sayede kodumuz daha sade, düzenli ve esnek hale gelir. Ancak aşırı yükleme yaparken dikkat etmeliyiz ki, metotların farklı parametrelerle çağrılması durumunda hangi metodun kullanılacağını belirlemek için uygun ve ayırt edici parametreler seçmeliyiz.

Geri dönüş tipi ayırt edici özellik olarak kabul görmediğinden, aynı parametrelere sahip geri dönüş değer tipi farklı olan fonksiyonlar derleme anında hataya neden olurlar. Yani iki metodun parametre sayısı ve parametre türleri aynı ise geri döndürdüğü değer tipleri farklı olsa bile bunların herhangi biri çağrılmak istendiğinde program derleme anında hata verecektir.

 

Yukarıdaki iki metot derleme hatasına neden olacaktır.

10.3. Metodu Geçersiz Kılma (Method Override)
C#'ta metot overriding, miras alınan bir sınıftaki metodun alt sınıfta (türetilen sınıf) tekrar tanımlanmasıdır. Yani, bir sınıf, bir başka sınıftan türetilirken, türetilen sınıf, temel sınıftaki bir metodu kendi ihtiyaçlarına göre geçersiz kılar ve kendi özel bir implementasyonunu sağlar. Bu sayede türetilen sınıf, temel sınıftaki metodu aynı imza (isim ve parametreler) ile kullanır, ancak farklı bir işlevsellik sunar.

Metodu geçersiz kılma, nesne yönelimli programlamanın temel kavramlarından biridir ve aynı adı taşıyan metotların farklı alt sınıflarda farklı davranışlar sergilemesini sağlayan çok biçimliliği destekler.

C#'ta bir metodu geçersiz kılmak (override etmek) için şu adımlar izlenir:

Temel sınıfta (base class) overridden (geçersiz kılınacak) metot tanımlanır. Bu metot virtual anahtar kelimesi ile işaretlenir.
Türetilen sınıfta (derived class) aynı isim ve imzaya sahip bir metot tanımlanır. Bu metot, override anahtar kelimesiyle işaretlenir.
Türetilen sınıftaki override edilen metot, temel sınıftaki metodunun işlevselliğini geçersiz kılar ve kendi işlevselliğini uygular.
Örnek:

Yukarıdaki örnekte, Sekil adında bir temel sınıf ve Dikdortgen adında bir alt sınıf bulunuyor. Sekil sınıfında Ciz adında bir metot tanımlanmış ve virtual anahtar kelimesiyle işaretlenmiştir. Ardından Dikdortgen sınıfında aynı isim ve imzaya sahip Ciz metodu override anahtar kelimesiyle geçersiz kılınmıştır. Bu sayede Dikdortgen sınıfının Ciz metodu, temel sınıftaki Ciz metodu yerine kendi içerisinde tanımlanan "Dikdörtgen çizildi." çıktısını verecektir. Ucgen sınıfı içinde aynı yapı söz konusu olacaktır.

Metot overriding sayesinde, türetilmiş sınıfın davranışını temel sınıfın davranışından farklı olarak değiştirebilir ve uygulama içinde farklı nesnelerin aynı adı taşıyan metotları çağırmasını sağlayabiliriz. Bu, nesneye yönelik programlama ve kalıtımın güçlü özelliklerinden biridir.

10.4. Değişken Sayıda Parametre Alan Metotlar
Metoda gönderilecek parametre sayısı bilinmediği durumlarda farklı sayıda parametre alacak yapıda metot tanımlamak mümkündür. Bu metotlar parametreleri dinamik bir dizi içinde depolayarak kullanılmasını sağlarlar.

Değişken sayıda parametre alan metot tanımlamak için params anahtar sözcüğü kullanılır.

Değişken sayıda parametre alan metotlar, metot imzasında params anahtar kelimesiyle tanımlanan bir dizi kullanır. Bu dizi, metodun son parametresi olmalıdır ve bir dizin türüne ait olmalıdır. Dizi, metoda verilen argümanları içerecektir.

Değişken sayıda parametre alan metotların nasıl kullanıldığına dair örnek bir C# kodu şu şekildedir.

 

Yukarıdaki örnek, Topla adında bir metot tanımlar ve "params int[] numbers" ifadesi ile çok sayıda parametre alır. Metot çağrıları sırasında, belirtilen tüm argümanlar numbers dizisine otomatik olarak aktarılır. Bu sayede, Topla metodu içinde bu dizi üzerinden argümanlara erişebilirsiniz.

params anahtar kelimesi sadece bir kez kullanılabilir yani bir metodun değişken sayıda değer alabilen bir tanem parametresi olabilir. Ve bu parametre son parametre olarak bulunmalıdır. Ayrıca, params anahtar kelimesi yalnızca diziler ve bir boyutlu dizi türleri için kullanılabilir.

Yukarıdaki örnekte "islemYap" metodu, birisi islem adında string türde diğeri ise params anahtar kelimesiyle tanımlanarak değişken sayıda argüman kabul edebilen numbers adlı parametre olmak üzere iki paramtre almaktadır. Metot içerisindeki "islem" parametresi ile belirtilen işleme göre, params ile gelen sayılar toplanarak ya da çarpılarak elde edilen sonuç değeri geri döndürülüyor. Eğer metoda geçilen işlem parametresi "topla" veya "carp" dışında bir değer ise sonuç olarak 0 döndürülüyor. Bu örnekte de olduğu gibi bir metodun değişken sayıda değer alabilen parametre dışında da parametreleri olabilir.

Örnek kod çalıştırıldığında aşağıdaki ekran çıktısı üretilecektir.

 

Değişken sayıda parametre içeren metotlar, aşırı yüklenmiş metotlar olduğunda değerlendirmeye alınmazlar. Metotların aşırı yüklenmesi konusunda bahsedilen özellikler onlar için de geçerli olur.

Yukarıdaki örnek uygulama çalıştırıldığında üretilen ekran çıktısı aşağıdaki gibi olacaktır.

 

10.5. Özyinelemeli (Recursive) Metotlar
C# dilinde, bir metodun kendi içinden çağrılmasına "recursive metot" denir. Recursive metotlar, kendilerini tekrarlayan bir şekilde çağırmak için kullanılır. Bu yaklaşım, bazı algoritma ve problemlerin daha anlaşılır ve basit bir şekilde ifade edilmesini sağlar. Recursive metotlar, özyinelemeli işlemleri daha kolay gerçekleştirebilmenizi sağlar.

Recursive metotların bazı özellikleri şunlardır:

Bir temel durum (base case) belirlemek önemlidir. Bu temel durum, metodun kendisini tekrar çağırmayı bırakmasını sağlayan durumdur. Aksi takdirde, metot sonsuz döngüye girebilir.
Recursive metotlar, genellikle daha küçük alt problemlere bölünmüş bir sorunu çözmek için kullanılır. Her tekrarda, sorunun boyutu küçülür ve sonunda temel duruma ulaşılır.
Recursive metotların performansı ve hafıza kullanımı konusunda dikkatli olunmalıdır. Derinlemesine çok sayıda çağrı yapılırsa, istenmeyen yığın taşması (stack overflow) hatasına yol açabilir.
Örnek olarak, faktöriyel hesaplamasını yapan bir recursive metot şu şekilde tanımlanabilir:

Yukarıdaki örnek, faktöriyel hesaplamasını yapan basit bir recursive metot içerir. Metot, verilen sayının faktöriyelini hesaplamak için kendisini (Factorial) n-1 değeriyle çağırır. Bu şekilde, her adımda problem boyutu küçültülür ve sonunda temel durum olan 0 veya 1'e ulaşılır.

Sonuç olarak, kodun çıktısı "5 sayısının faktöriyeli = 120 " olacaktır.




Bölüm Özeti
Bu bölümde, C# dilinin temel yapı taşlarından olan metotlar ve onların çeşitli özellikleri incelenmiş olup, metotlar aracılığıyla kodun modüler hale getirilmesini, tekrarın önlenmesini ve daha okunabilir bir yapı oluşturulmasını öğrenerek, yazılım geliştirme süreçlerindeki becerilerinizi güçlendirmeniz mümkün olacaktır.

Metotların farklı durumlara uygun olarak farklı sayıda ve türde parametrelerle kullanılmasını sağlayan değişken sayıda parametre alan metotlar, kodun esnekliğini artırarak daha geniş bir kullanım alanı sunmaktadır. Bu bölümde, params anahtar sözcüğü ile tanımlanan değişken sayıda parametre alan metotların nasıl oluşturulduğu ve kullanıldığı örneklerle anlatılmıştır. Değişken sayıda parametre alan metotların avantajlarını ve dikkat edilmesi gereken noktaları anlayarak, programlarını daha geniş ve kullanıcı dostu hale getirebilirsiniz.

Metot aşırı yükleme, aynı metot adı altında farklı parametrelerle birden çok metot tanımlama yeteneği sunar. Bu sayede, kodun daha anlaşılabilir ve düzenli olmasını sağlayarak yazılım geliştirme süreçlerini kolaylaştırır. Bu bölümde, metot aşırı yükleme konsepti ve nasıl kullanılacağı detaylı örneklerle açıklanmıştır. Metot aşırı yükleme ile kod tekrarını önleyerek ve daha az karmaşık yapılar oluşturarak yazılım projelerinize katkıda bulunabilirsiniz.

Yine nesne yönelimli programlamanın temel taşlarından biri olan metot geçersiz kılma konusu da bu bölümde anlatılan konular arasındadır. Metot geçersiz kılma, türetilmiş sınıfların, temel sınıfta tanımlanan metotları kendi ihtiyaçlarına uygun şekilde değiştirmesini sağlar ve böylece programcılar kodlarını daha esnek ve uyumlu hale getirebilirler.

Son olarak bir metodun kendisini doğrudan ya da dolaylı olarak çağırdığı yapılar olan özyinelemeli metotlar konusu örneklerle anlatılmıştır. Özyinelemeli metotlar, bir metot içindeki kod bloklarından birinin, aynı metodu tekrar çağırarak işlemi yineleyen bir yapı oluşturmasıdır. Bu tür metotlar, bir problemin daha küçük alt problemlere indirgenerek çözülmesini sağlar ve bazı algoritmaların uygulanmasında önemli bir rol oynar.




Kaynakça
Brett McLaughlin, Gary Pollice, David West, Head First Object-Oriented Analysis and Design, 2006

Jack Purdum, Beginning Object–Oriented Programming with C#, 2012

Fahrettin Erdinç, C# ile Nesne Tabanlı Programlama, 2021

Dr.Metin Bilgin, Murat Eser, C# ile Nesne Tabanlı Programlama, 2021

Dan Clark, Beginning C# Object-Oriented Programming, 2013

Dr. Ahmet Ali SÜZEN / Dr. Kıyas KAYAALP / Mehmet Ali ŞİMŞEK, C# Çözümlü Bankası, 2022

NESNEYE YÖNELİK PROGRAMLAMA
10. Metot Aşırı Yükleme
Soru 1:
Bir metoda parametre olarak verilen değer türü değişkenin değeri yerine bellek adresinin gönderilmesi için kullanılan anahtar sözcük hangisidir?

(Çoktan Seçmeli)


new


ref


static


operator


params



Soru 2:
C#'ta bir metodun farklı türde veya sayıda parametrelerle çağrılabilmesini sağlayan özellik aşağıdakilerden hangisidir?

(Çoktan Seçmeli)


Değişken Sayıda Parametre Alan Metotlar


Metot Overriding


Metot Overloading


Recursive Metotlar


Metot İmzası



Soru 3:
C#'ta bir metodun aynı isim ve imza ile türetilmiş sınıflarda değiştirilebilmesini sağlayan yapı aşağıdakilerden hangisidir?

(Çoktan Seçmeli)


Değişken Sayıda Parametre Alan Metotlar


Metot Overriding


Metot Overloading


Recursive Metotlar


Metot İmzası



Soru 4:
C#'ta farklı sayıda parametre kabul edebilen yapıda metotlara ne ad verilir ?

(Çoktan Seçmeli)


Değişken Sayıda Parametre Alan Metotlar


Metot Overloading


Metot Overriding


Recursive Metotlar


Metot İmzası



Soru 5:
Aşağıda verilen metodun çağırılması için yazılan seçeneklerden hangisi yanlıştır?



(Çoktan Seçmeli)


















Soru 6:
C#’ta metot geçersiz kılma (overriding) işlemi ile ilgili verilen bilgilerden hangisi yanlıştır?

(Çoktan Seçmeli)


Temel sınıfta (base class) overridden (geçersiz kılınacak) metot tanımlanır. Bu metot virtual anahtar kelimesi ile işaretlenir.


Türetilen sınıfta (derived class) aynı isim ve imzaya sahip bir metot tanımlanır. Bu metot, override anahtar kelimesiyle işaretlenir.


Türetilen sınıftaki override edilen metot, temel sınıftaki metodunun işlevselliğini geçersiz kılar ve kendi işlevselliğini uygular.


Metot geçersiz kılma işlemi aynı isme sahip farklı parametrelerle tanımlanan birden fazla metodu ifade eder.


Aynı adı taşıyan metotların farklı alt sınıflarda farklı davranışlar sergilemesini sağlayan çok biçimliliği destekler.



Soru 7:
C# dilinde metot overloading ve method overriding arasındaki fark nedir?

(Çoktan Seçmeli)


Metot Overloading, aynı isme sahip farklı metotları farklı sınıflarda tanımlamaktır, Method Overriding ise aynı sınıf içinde farklı parametre tipleri veya sayılarıyla aynı isimde birden fazla metot tanımlamaktır.


Metot Overloading, bir üst sınıfta tanımlanan metodu alt sınıfta aynı isimle tekrar tanımlamak iken, Method Overriding, aynı sınıf içinde farklı parametre tipleri veya sayılarıyla aynı isimde birden fazla metot tanımlamaktır.


Metot Overloading, aynı isme sahip farklı sınıflarda tanımlanan metotlardır, Method Overriding ise bir üst sınıfta tanımlanan metotları alt sınıfta aynı isim ve parametrelerle tekrar tanımlamaktır.


Metot Overloading, alt sınıfta bir üst sınıfta tanımlanan metotları aynı isim ve parametrelerle tekrar tanımlamak iken, Method Overriding, aynı sınıf içinde farklı parametre tipleri veya sayılarıyla aynı isimde birden fazla metot tanımlamaktır.


Metot Overloading, aynı sınıf içinde farklı parametre tipleri veya sayılarıyla aynı isimde birden fazla metot tanımlamak iken, Method Overriding, alt sınıfta bir üst sınıfta tanımlanan metodu aynı isim ve parametrelerle tekrar tanımlamaktır.



Soru 8:
C#'ta belirli bir işlemi gerçekleştiren ve tekrar tekrar kullanılabilen kod bloklarına ne ad verilir?

(Çoktan Seçmeli)


Değişken Sayıda Parametre Alan Metotlar


Metot Overloading


Metot Overriding


Recursive Metotlar


Metotlar



Soru 9:
Aşağıda verilen kod parçasındaki metot, hangi özel metot türüne örnek teşkil eder?



(Çoktan Seçmeli)


Değişken Sayıda Parametre Alan Metotlar


Metot Aşırı Yükleme (Overloading)


Metot Geçersiz Kılma (Overriding)


Özyinelemeli (Recursive) Metotlar


Soyut Metot



Soru 10:
Bir metodun sonlandırılmasını ve elde edilen değerin metodun çağırıldığı noktaya geri döndürülmesini sağlayan anahtar sözcük aşağıdakilerden hangisidir?

(Çoktan Seçmeli)


return


static


override


params


operator
