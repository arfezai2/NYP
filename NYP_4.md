NESNEYE YÖNELİK PROGRAMLAMA
8. Sınıf Hiyerarşisine İlişkin Kavramlar
8. Sınıf Hiyerarşisine İlişkin Kavramlar



Özlü Söz
Kodunuzda NE yerine NEDEN'e odaklanmak sizi daha iyi bir geliştirici yapar.

- Jordi Boggiano




Kazanımlar
Sınıf Hiyerarşisine ilişkin kavramlar hakkında bilgi edinir.
Kalıtım nedir? Ne için kullanılır? öğrenir.
Mühürlü Sınıflar nedir? Neden kullanılır? öğrenir.
Bileşimin (composition) ne olduğunu ve kalıtım ile ilişkisini öğrenir.
Çok biçimlilik (polymorphism) nedir? Nasıl ve neden kullanılır? öğrenir.

Birlikte Düşünelim
Kalıtım nedir? Neden ve nasıl kullanılır? Avantajları nelerdir?
C#’ta çoklu kalıtım nasıl uygulanır?
Kalıtım ile Bileşim arasında ne fark vardır?
Sealed Sınıflar nedir? Neden ihtiyaç vardır?
Çok biçimlilik türleri nelerdir? Nasıl kullanılır?



Başlamadan Önce
Bu bölümde, nesneye yönelik programlamanın sınıf hiyerarşisi yapısına yönelik kavramları ve bu kavramların C#’ta nasıl kullanıldığı örneklerle açıklanacaktır.

Bu kavramlardan kalıtım, bir sınıfın başka bir sınıftan özellikleri ve davranışlarını miras alabilmesini sağlar. Bu, kodun tekrarını önler ve kodun yeniden kullanılabilirliğini artırır. Çoklu kalıtım ise bir sınıfın birden fazla sınıftan özellik ya da davranışlarını miras alması durumudur. C#’ta doğrudan çoklu kalıtıma izin verilmez. Bazı durumlarda ise kalıtımın engellenmesi istenebilir. Kalıtımı engellenmiş sınıflara ise mühürlü sınıflar denir.

Bu bölümde inceleyeceğimiz bir diğer yapı ise Bileşim (Composition) olacaktır. C#'ta bileşim, nesne tabanlı programlamada önemli bir tasarım desenidir ve kalıtımın alternatifi olarak ifade edilebilir.

Sınıf hiyerarşisine ilişkin diğer bir kavram ise Çok Biçimlilik (Polymorphism)’tir. Çok biçimlilik, aynı işlemin farklı şekillerde gerçekleştirilebilmesini ifade eder. Bu, bir işlevin birden fazla şekilde uygulanabilmesini ve farklı nesnelerin aynı işlevi çağırabilmesini sağlar.

Nesneye yönelik programlama, modern yazılım geliştirmede vazgeçilmez bir yaklaşımdır ve C# gibi güçlü bir dil ile birleştiğinde etkileyici sonuçlar elde edilir. Bu bölümde, C# dilindeki sınıf hiyerarşisini anlamak için temel bir altyapı oluşturacağız. Bu bilgiyi kullanarak, daha karmaşık ve esnek yazılım projeleri geliştirme yeteneğinizi artırabilirsiniz.



8.1. Kalıtım (Inheritance)
Kalıtım, bir sınıfın (ya da tipin) özelliklerini ve davranışlarını başka bir sınıfa aktarma sürecidir. Bu sayede, var olan bir sınıfın (üst sınıfın veya ana sınıfın) özelliklerini yeni bir sınıfa (alt sınıfın veya türetilmiş sınıfın) miras alabilir ve bu özellikleri değiştirerek veya genişleterek yeni bir sınıf oluşturabiliriz. Kalıtım, C#'ta kod tekrarını önlemeye, kodu daha organize hale getirmeye ve sınıflar arasında hiyerarşi oluşturmaya yardımcı olur.

Kalıtımın temel amacı, mevcut kodun tekrar kullanımını sağlamak ve bakımı ile genişlemesini kolaylaştırmaktır. Bir sınıfın özellikleri (alanlar) ve davranışları (metotlar) alt sınıflara miras yoluyla geçirilebilir. Üst sınıftan miras alınan özellikler ve davranışlar alt sınıf tarafından kullanılabilir veya yeniden tanımlanabilir.

C#'ta kalıtımın temel sözdizimi şu şekildedir:

Örneğin, aşağıdaki kodda bir "Araba" sınıfını ve bu sınıftan türetilmiş bir "SporAraba" sınıfını görebiliriz:

 

Yukarıdaki örnekte, "SporAraba" sınıfı "Araba" sınıfından türetilmiştir yani onun alt sınıfıdır. (AltSinif : AnaSinif). Dolayısıyla, "SporAraba" sınıfı "Araba" sınıfının özelliklerini (Marka ve Model) ve davranışlarını (Calistir() metodu) miras alacaktır.

Böylece SporAraba sınıfından türetilecek olan nesneler hem Araba sınıfın hem de SporAraba sınıfının özellik ve davranışlarını kullanabileceklerdir.

NYP’de bir sınıfın birden fazla üst sınıftan özellikler ve davranışlar miras almasına olanak tanıyan çoklu kalıtım da mümkündür. Bu yöntem, birçok programlama dilinde desteklenir ve birçok durumda oldukça kullanışlı olabilir. Ancak çoklu kalıtımın bazı durumlarda karmaşıklığa yol açabileceği unutulmamalıdır. Örneğin, birden fazla üst sınıfın aynı isimde özellikleri veya metotları olabilir ve bu durumda alt sınıfta hangi özelliğin kullanılacağı belirsizlik yaratabilir. Bu tür durumları çözmek için çeşitli programlama dilleri, farklı çözümler sunar. Bazı diller çoklu kalıtımı desteklemez veya kısıtlar getirirken, diğerleri çoklu kalıtımı daha esnek bir şekilde yönetmeye imkân tanır.

C# dilinde doğrudan çoklu kalıtım (multiple inheritance) mümkün değildir, bir sınıf yalnızca tek bir sınıftan kalıtım alabilir. Bu, dilin temel özelliklerinden biridir ve birden fazla sınıftan kalıtım almak için doğrudan anahtar sözcük veya dil yapıları yoktur.

Ancak C# dilinde çoklu kalıtıma benzer bir özellik sağlayan arayüzler (interfaces) bulunmaktadır. Arayüzler, bir sınıfın birden fazla arayüzden türetilebileceği ve bu arayüzlerde tanımlanan metotları, özellikleri ve olayları uygulayabileceği yapılar olarak işlev görür. Bu şekilde, C# dilinde çoklu kalıtımın bazı avantajları sağlanabilirken, aynı zamanda belirli kısıtlamalarla da karşılaşılır.

Arayüzler, farklı sınıflar arasında benzer davranışları tanımlamak ve bir sınıfın birden fazla davranışı uygulamasını sağlamak için kullanışlıdır. Ayrıca, birden fazla arayüzü bir sınıfa uygulayarak, C# dilinde çoklu kalıtıma benzer bir yapı oluşturulabilir.

Örnek olarak:

 

Bu örnekte, "Circle" sınıfı hem "IShape" arayüzünden hem de "IColor" arayüzünden türetilmiştir, böylece hem çizme hem de renklendirme davranışlarını uygulayabilir. Ancak unutulmamalıdır ki arayüzlerde yalnızca metot bildirimleri bulunur, içerikleri sınıf tarafından doldurulmalıdır. Dolayısıyla, çoklu kalıtımın tam olarak yerini almasa da, benzer sonuçları elde etmek için C# dilinde arayüzler kullanılabilir.

Sonuç olarak, çoklu kalıtım, programcılara kodu daha yeniden kullanılabilir, düzenli ve kategorize edilmiş hale getirme fırsatı sunar, ancak doğru şekilde yönetilmesi önemlidir. Günümüzde bazı diller, çoklu kalıtım yerine arayüzler veya soyut sınıflar gibi diğer miras alma tekniklerini tercih etmektedir. Bu sayede kodun daha sade ve anlaşılır olması hedeflenmektedir.

Kalıtımın sağladığı avantajlar şunlardır:

1. Kod Tekrarını Önler:

Kalıtım, ortak özelliklere sahip sınıfları tekrar tekrar tanımlamaktan kaçınmamızı sağlar. Ana sınıfta tanımlanan özellikler ve davranışlar, alt sınıflar tarafından miras alınır ve tekrar tekrar yazmak gerekmez. Bu, kodun tekrar kullanılabilirliğini artırır ve kodu daha az hata ve tutarlılıkla geliştirmemize yardımcı olur.

2. Kodun Yeniden Kullanılabilirliğini Artırır:

Kalıtım sayesinde, mevcut bir sınıftaki özellikleri ve davranışları başka bir sınıfta kullanabiliriz. Bu, farklı sınıflar arasında ortak işlevselliği paylaşmak için önemli bir yoldur ve kodun yeniden kullanılabilirliğini artırır. Bir kez yazılan kod, farklı senaryolarda veya projelerde kullanılabilir, böylece yazılım geliştirme sürecinde zaman ve emek tasarrufu sağlanır.

3. Kodun Bakımını Kolaylaştırır:

Eğer bir üst sınıftaki özelliklerde veya davranışlarda değişiklik yaparsak, bu değişiklik otomatik olarak tüm alt sınıflara yansır. Bu, kodun bakımını kolaylaştırır ve değişikliklerin tüm sisteme tutarlı bir şekilde uygulanmasını sağlar. Böylece, büyük projelerde ve karmaşık sınıf yapılarında, değişikliklerin yönetimi daha kolay olur.

4. Polimorfizm (Çok Biçimlilik) Sağlar:

C#'ta kalıtım sayesinde polimorfizm elde ederiz. Polimorfizm, bir nesnenin birden fazla biçimde davranabilmesi anlamına gelir. Yani, türetilmiş sınıfların, üst sınıfın arayüzüyle kullanılabileceği ve üst sınıfın referanslarıyla alt sınıflara erişimin sağlanabileceği anlamına gelir. Bu, kodun esnek ve genişletilebilir olmasını sağlar.

5. Kodu Daha Organize Hale Getirir:

Kalıtım, sınıflar arasında bir hiyerarşi oluşturur ve birbirleriyle ilişkili sınıfların düzenli bir şekilde organize edilmesini sağlar. Bu, büyük projelerde kodun anlaşılabilirliğini artırır ve geliştiricilerin kodu daha iyi yönetmelerine yardımcı olur.

6. Kodu Soyutlama İle Destekler:

Kalıtım, soyutlama kavramıyla birleşerek, bir sınıfın temel özelliklerini soyut bir şekilde tanımlamasını ve daha spesifik alt sınıfların bu temel özellikleri somut bir şekilde uygulamasını sağlar. Bu, kodun daha anlamlı ve sürdürülebilir olmasını sağlar.

Kalıtımın tüm bu avantajları, C#'ın nesne tabanlı programlama paradigması içinde etkin bir şekilde kullanılmasını sağlar. Ancak, kalıtımın aşırı kullanımı veya yanlış kullanımı, karmaşık sınıf hiyerarşilerine ve bakım zorluklarına yol açabilir. Bu nedenle, kalıtımı dikkatli ve uygun bir şekilde kullanmak, yazılımın uzun vadeli başarısı için önemlidir. Alternatif olarak, bazı durumlarda bileşim (kompozisyon) gibi farklı tasarım desenleri kullanılabilir.

Kalıtımın kullanıldığı bir başka C# kod örneğini inceleyelim.

 

Bu örnekte, "Personel" sınıfı bir üst sınıf olarak tanımlanmıştır. "Mudur" sınıfı ise "Personel" sınıfından kalıtım alarak alt sınıf (türetilmiş sınıf) olarak tanımlanmıştır. "Mudur" sınıfı, "Personel" sınıfındaki özelliklere (Ad ve Yas) ve davranışlara (BilgiVer() metodu) erişebilir.

"Mudur" sınıfına ek olarak, "Mudur" sınıfına özgü "YoneticiSeviyesi" özelliği ve "MudurlukYap()" metodu eklenmiştir. Bu yeni özellik ve davranışlar "Mudur" sınıfının kendine özgüdür ve "Personel" sınıfından miras alınmamıştır.

Ana programda, "Mudur" sınıfından bir nesne oluşturulmuş ve bu nesne "Personel" sınıfından kalıtım sayesinde hem "BilgiVer()" metodu gibi genel davranışları kullanabilir hem de kendi özgü "MudurlukYap()" metodunu kullanabilir.

8.2. Mühürlü Sınıf (Sealed Class)
Mühürlü Sınıf (Sealed Class), başka sınıfların bu sınıfı miras almasını engelleyen bir özelliğe sahip olan sınıflardır. "sealed" anahtar kelimesi, bir sınıfın türetilmiş (derived) sınıflar tarafından miras alınmasını yasaklamak için kullanılır.

C#'ta varsayılan olarak tüm sınıfların özellik ya da davranışları başka sınıflar tarafından miras alınabilir. Ancak, bazı durumlarda, bir sınıfın daha fazla miras alınmasını istemeyebiliriz. İşte bu tür durumlarda "sealed" anahtar kelimesi kullanılır.

Örnek:

Yukarıdaki örnekte, "MyClass" adlı sınıfın türetilmiş sınıflar tarafından miras alınması engellenmiştir. Yani, "MyClass" sınıfından başka bir sınıf türetilemez. Sealed sınıflar, genellikle temel yapılarının değiştirilmesi istenmeyen ve bütünlükleri korunmak istenen sınıflarda kullanılır. Böylece, sınıf hiyerarşisini daha kontrol edilebilir ve anlaşılır hale getirmek mümkündür.

8.3. Bileşim (Composition)
C#'ta bileşim (composition), nesne tabanlı programlamada önemli bir tasarım desenidir ve kalıtımın alternatifi olarak ifade edilebilir. Bileşim, sınıflar arasında bir ilişki kurmak için kullanılan bir yöntemdir ve bir sınıfın başka bir sınıf içerisinde kullanılması anlamına gelir. Bu şekilde, bir sınıfın özelliklerini ve davranışlarını başka bir sınıfta kullanabilir ve yeniden kullanılabilir kodlar yazmış oluruz.

Kalıtım, nesne tabanlı programlamada “is-a” ilişkisini ifade ederken bileşim ise "has-a" ilişkisini ifade etmektedir. Yani, bir sınıfın başka bir sınıfı içinde barındırdığını ifade eder. Birçok durumda, kalıtım yerine bileşim kullanmak, kodun daha esnek, sürdürülebilir ve anlaşılır olmasını sağlar ve az bağımlı bir yapı oluşturur. Ayrıca, aşırı kalıtımın neden olabileceği bazı sorunları önlemek için de tercih edilebilir.

C#'ta bileşimi şu şekilde gerçekleştirebiliriz:

1. Sınıf içerisinde Nesne Oluşturma:

Bir sınıf, başka bir sınıfı içerisinde bir nesne örneği oluşturarak bileşim gerçekleştirebilir. Bu, bir sınıfın diğer sınıfa ait özellik ve davranışları kullanmasını sağlar.

Örnek olarak, bir "Telefon" sınıfını ve bu sınıfa "Pil" adında başka bir sınıfın nesnesini ekleyelim:

 

Yukarıdaki örnekte "Telefon" sınıfı, "Pil" sınıfından bir nesne içerir. Bu sayede "Telefon" sınıfı, "Pil" sınıfının özelliklerini ve davranışlarını kullanabilir. Böylece "TelefonunPili" özelliği sayesinde, telefonun pil kapasitesi ve tipi gibi bilgilere erişebiliriz.

Bilgisayar ve işlemcisi arasındaki bileşim ilişkinin kodlandığı C# örneğini inceleyelim.

 

Bu örnekte, "Islemci" sınıfı bir bileşen sınıfıdır ve "Bilgisayar" sınıfı içerisinde kullanılmak üzere tasarlanmıştır. "Bilgisayar" sınıfı, "Islemci" sınıfını içerisinde barındırarak bileşim (composition) örneğini göstermektedir.

"Islemci" sınıfı, "Bilgisayar" sınıfı tarafından içerisinde bir nesne olarak kullanılır (private Islemci bilgisayarinIslemcisi;). "Bilgisayar" sınıfının yapıcı (constructor) metodu içinde bir "Islemci" nesnesi oluşturularak, bu alana bağlanır (bilgisayarinIslemcisi = new Islemci()). Böylece "Bilgisayar" sınıfı, "Islemci" sınıfının özelliklerini ve metotlarını kullanabilir.

Ana programda, "Bilgisayar" sınıfından bir nesne oluşturulmuştur. "Bilgisayar" sınıfı, "Islemci" sınıfının özelliklerini ve metotlarını kullanırken, aynı zamanda kendi özelliklerini ve davranışlarını da kullanır. "Bilgisayar" sınıfı, "Islemci" sınıfını içerisinde kullanarak, "Islemci" sınıfının işlevselliğini kendi içerisinde kullanan bir bileşim örneği oluşturmuş oluruz.

2. Arabirim (Interface) Kullanımı:

Bileşim, sınıflar arasında birleşme ve iş birliği sağlamak için arayüzlerin kullanılmasıyla da gerçekleştirilebilir. Bir sınıf, başka bir sınıfın bir arayüzünü uygulayarak, o arayüzde tanımlanan davranışları alabilir ve kullanabilir.

Örnek olarak, bir "OyunKarakteri" sınıfı ve bu sınıfa ait bir "Silah" arayüzü oluşturalım:

 

Yukarıdaki örnekte "OyunKarakteri" sınıfı, "Silah" arayüzünü uygulayarak "AtesEt()" metodu ile ateş etme davranışını alır. Böylece, "OyunKarakteri" sınıfı, "Silah" arayüzündeki davranışları kullanabilir ve aynı zamanda kendi özelliklerini ve davranışlarını da tanımlayabilir.

İşlemci – bilgisayar ilişkisini bu defa interface yapı ile kodladığımız aşağıdaki örneği inceleyelim.

 

Bu örnekte, "IIslemci" adında bir bileşen arayüzü tanımlanmıştır. "IIslemci" arayüzü, "Islemci" sınıfında uygulanmıştır. "Bilgisayar" sınıfı, "IIslemci" arayüzünden referans alarak bir "Islemci" nesnesi içermez; bunun yerine "IIslemci" arayüzüne gönderilen bir nesneyi kullanır.

Ana programda, önce "Islemci" sınıfından bir nesne oluşturulur. Sonrasında "Bilgisayar" sınıfı, "IIslemci" arayüzü üzerinden bu "Islemci" nesnesini alarak bileşim ilişkisini gerçekleştirir. Böylece "Bilgisayar" sınıfı, "IIslemci" arayüzündeki metodu kullanarak, "Islemci" sınıfının işlevselliğini kendi içerisinde kullanan bir bileşim örneği oluşturmuş oluruz. Bu yapı, kodun daha esnek ve genişletilebilir olmasını sağlar, çünkü farklı işlemci tiplerini "IIslemci" arayüzünü uygulayan sınıflarla değiştirerek kolayca kullanabiliriz.

Bileşim, kodun esnekliğini artırır ve özellikle çok karmaşık veya sık değişen sistemlerde tercih edilen bir yöntemdir. Kalıtımın aksine, sınıflar arasında sıkı bir bağlantı kurmadan iş birliği sağlar ve kodun yeniden kullanılabilirliğini artırır. Bu nedenle, doğru senaryolarda bileşimi kullanmak, C#'ta iyi bir yazılım tasarımı için önemlidir.

8.4. Çok Biçimlilik (Polymorphism)
Bilgisayar biliminde çok biçimli bir nesne, birden fazla forma bürünebilen bir nesnedir. Nesnenin hangi formu aldığı ve nesnenin hangi bölümünün dönüştüğü, çok biçimliliğin türüne bağlı olarak değişir.

Ne zaman dönüştüğüne göre iki başlık altında incelenir.

Derleme Zamanı (Compile-time) Çok Biçimlilik
Çalışma Zamanı (Run-time) Çok Biçimlilik
Hangi bölümünün dönüştüğüne göre de yine 2 türü vardır.

Metot (Method)
Nesne (Object)
Derleme zamanı (Compile-time) Çok Biçimlilik:

Dönüşüm zamanında, yani programın derleme anında belirlenen türlere göre gerçekleşir.

Bu tür çok biçimlilik türü, genellikle metotların aşırı yüklenmesi (overloading) veya metot şablonları (template) kullanılarak elde edilir.

Dönüşüm, derleme aşamasında yapıldığı için, çalışma zamanında performansı artırır ve daha hızlıdır.

Çalışma Zamanı (Run-time) Çok Biçimlilik:

Programın çalışma zamanında belirlenen türlere göre gerçekleşir.

Bu çok biçimlilik türü, genellikle kalıtım (inheritance) ve sanal metotlar (virtual metotlar) kullanılarak elde edilir.

Dönüşüm, çalışma zamanında gerçekleştiği için, nesnelerin türleri çalışma zamanında belirlenir ve bu sayede farklı nesne türlerine aynı arayüz üzerinden erişim sağlanabilir.

Dönüşüm işlemi:

Metot (Method) dönüşümü:

Bir nesnenin içindeki metotların, çok biçimli özellik göstermesi demektir.

Yani aynı isimli metotlar, farklı parametreler veya türlerle farklı davranışlar sergileyebilir.

Nesne (Object) dönüşümü:

Bir nesnenin farklı alt sınıflardan türetilmiş olması ve bu nesnelerin aynı üst sınıf türüne atanabilmesi durumudur.

Bu sayede, üst sınıf türünden oluşturulan bir nesne, alt sınıfların davranışlarını alabilir böylece genişletilebilirlik ve esneklik sağlanır.

"Programlama dilleri ve tür teorisi bağlamında, çok biçimlilik, farklı türlerdeki varlıklara tek bir arayüz sağlama veya çoklu farklı türleri temsil etmek için tek bir sembolün kullanılmasıdır."

Çok biçimlilik, Nesne Tabanlı Programlamada (OOP) önemli bir kavramdır. Nesneler sınıflar olarak tanımlanır ve özellikleri ile metotları olabilir. Örneğin, "Araba" adında bir sınıf tanımlayabiliriz. Bu sınıfın şu özelliklere ve metotlara sahip olması mümkündür:

Özellikler: Renk, Marka, Model, Mevcut hız

Metotlar: Git, Dur, Park Et, Sola Dön, Sağa Dön

Yukarıdaki "Araba" nesnesinin çok biçimli olması için, özellikleri ve metotları aynı "Araba" sınıf adı kullanılarak kod içinde farklı türlerde çağrılabilir. Yani, "Araba" nesnesi, kod içinde nasıl kullanıldığına bağlı olarak farklı türleri çağırabilir. Bu sayede, farklı tipteki nesneleri ortak bir arayüzle yönetmek ve kullanmak mümkün olur.

 

Resim 10. Çok Biçimlilik Türleri

4 Temel Çok Biçimlilik türü vardır:

1. Alt Tür Çok Biçimlilik (Subtype Polymorphism (Runtime))

Alt tür polimorfizmi, en yaygın polimorfizm türüdür. Genellikle birisi "Nesne polimorfik" dediğinde kastedilen de bu türdür.

Alt tür polimorfizmi, aynı sınıf adını birden çok alt türü temsil etmek için kullanır.

Yukarıdaki örnekte, Vehicle adında bir ana sınıf ve ondan türetilmiş iki alt sınıf olan Car ve Motorcycle sınıfları tanımlanmıştır. Vehicle sınıfının Drive() metodu sanal (virtual) olarak işaretlenmiştir, böylece alt sınıflar bu metodu ezerek kendi davranışlarını sergileyebilirler.

Main metodu içinde Vehicle türünden üç nesne oluşturulur. Birincisi temel sınıfın kendisi iken diğer ikisi alt sınıflardan türetilmiş nesnelerdir. Daha sonra, bu nesnelerin Drive metodu çağrılır. Bu durumda, alt sınıflar olan Car ve Motorcycle sınıflarının Drive metotları, temel sınıf olan Vehicle sınıfının metodu yerine çağrılır. Bu, alt tür polimorfizminin bir örneğidir ve nesnelerin gerçek türlerine bağlı olarak farklı davranışlar sergilemesine olanak tanır.

Program çalıştırıldığında ekran çıktısı şu şekilde olur.

 

2. Parametrik Çok Biçimlilik (Parametric Polymorphism (Overloading))

Parametrik çok biçimlilik (Aşırı Yükleme), özellikle tek bir işlevi (aynı kodu) birden çok türle etkileşimde bulunmak için kullanma olanağı sağlar.

Bir örnek, türlerin bir listesi olabilir. Parametrik polimorfizm, bu listedeki öğelerin türünden bağımsız olarak öğeleri kaldırma, ekleme veya değiştirme işlemlerini gerçekleştirebilir.

Aşağıdaki kod, C# dilinde yazılmış bir parametrik polimorfizm örneğidir:

 

Yukarıdaki örnekte, GenericList<T> adında genel (generic) bir sınıf oluşturulmuştur. Bu sınıf, herhangi bir tür (int, string, vb.) için liste işlemlerini gerçekleştirebilecek şekilde tasarlanmış olup Add, Remove ve Print metotları, listedeki öğeleri eklemek, kaldırmak ve listeyi yazdırmak için kullanılmaktadır. Bu sayede, aynı kod bloğunu farklı türlerle çalıştırmamıza olanak tanır ve parametrik polimorfizmi uygular. Main metodu içinde hem int hem de string türlerini kullanarak iki farklı liste örneği oluşturulmuştur.

Çalıştırıldığında ekran çıktısı şöyle olacaktır.

 

3. Geçici Çok Biçimlilik (Ad Hoc Polymorphism (Compiler-time))

Geçici çok biçimlilik için, aynı ada sahip işlevler farklı türler için farklı davranır.

Yukarıdaki örnek, MathOperations sınıfının içinde aynı isme sahip üç farklı Add metodu içermektedir. Bu metotlar farklı türler için işlem yaparlar. int, double ve string türlerine toplama işlemi uygulayan ayrı ayrı metotlar tanımlanmıştır.

Main metodu içinde MathOperations sınıfından bir nesne oluşturulur ve her metot farklı türlerle çağrılır. Bu durumda, Add metodunun farklı türlerle farklı işlemler gerçekleştirebildiği görülür. Bu özellik, geçici polimorfizmin bir örneğini oluşturur, çünkü aynı isme sahip Add metodu farklı türler için farklı davranışlar sergiler.

Program çalıştırıldığında ekran çıktısı şöyle görünür.

 

4. Tür Dönüşümü Çok Biçimliliği (Coercion Polymorphism (Casting))

Coercion Polymorphism, diğer bir adıyla tür dönüşümü (casting), programlama dillerinde bir türün başka bir türe otomatik olarak dönüştürülmesi sürecini ifade eder. Bu dönüşüm işlemi, bir değişkenin veya ifadenin türünün, başka bir türle uyumlu olacak şekilde değiştirilmesini içerir.

Tür dönüşümü, programcıların farklı türler arasında veri taşımasını ve uyumsuz türler arasında işlem yapabilmesini sağlar. Dönüşüm, bazen otomatik olarak gerçekleştirilir bazen de programcının belirlemesi gerekebilir.

Örneğin, C# dilinde tamsayı bir değişkeni ondalıklı sayıya dönüştürmek istediğinizde veya bir ondalıklı sayıyı tamsayıya dönüştürmek istediğinizde, bu dönüşümler tür dönüşümü (casting) ile gerçekleştirilir.

Bu örnekte, num1 değişkeni tamsayıdır ve onu bir ondalıklı sayı olan double türüne dönüştürmek için (double) tür dönüşüm operatörü kullanılır. Aynı şekilde, num2 değişkeni ondalıklı sayıdır ve onu bir tamsayı olan int türüne dönüştürmek için (int) tür dönüşüm operatörü kullanılır.

Program çalıştırışdığında görünecek ekran çıktısı şöyle olacaktır.

 

Bu tür dönüşümleri, değişkenlerin farklı türlerle uygun bir şekilde işlem yapmasını sağlamak için kullanabiliriz. Ancak, dönüşüm sırasında veri kaybı veya uyumsuzluk olabileceği unutulmamalıdır, bu nedenle dönüşüm işlemleri dikkatli bir şekilde yapılmalıdır.

C#'ta "Çok Biçimlilik" (Polymorphism), nesne tabanlı programlamanın önemli bir özelliğidir. "Çok Biçimlilik" terimi, bir nesnenin birden fazla biçimde davranabilmesi anlamına gelir. Yani, farklı sınıfların aynı isimli metotları çağrıldığında, her bir sınıfın kendi özel davranışını sergilemesini sağlayan mekanizmadır. Bu, kodun esnek ve genişletilebilir olmasını sağlar.




Bölüm Özeti
Bu bölümde, C# programlama dilindeki sınıf hiyerarşisine ilişkin nesneye yönelik programlama kavramları ele alınmıştır. Nesneye yönelik programlama, yazılım geliştirme alanında büyük öneme sahip bir programlama paradigmasıdır. C#, bu kavramları uygulamak için zengin bir dil olarak, sınıflar arasındaki ilişkileri yönetmek ve kodun yeniden kullanılabilirliğini ve bakımını kolaylaştırmak için güçlü araçlar sunar.

Bölümde kalıtım, çoklu kalıtım, mühürlü sınıf, bileşim ve çok biçimlilik kavramları açıklanıp C# diliyle nasıl uygulanacağı örnekler üzerinden anlatılmıştır.

C#'ta sınıf hiyerarşisinin temelini oluşturan kalıtım, bir sınıfın başka bir sınıftan özellikleri ve davranışlarını miras almasına olanak tanır. Sınıfların başka sınıflardan miras alarak nasıl türetileceği, temel sınıfların işlevlerinin nasıl genişletileceği, çoklu kalıtımın nasıl yapılabileceği ve özellik ile davranışlarının miras alınması istenmeyen sınıfların kalıtım özelliklerinin nasıl engelleneceği gibi konular da yine bu bölümde örneklerle açıklanmıştır.

Çok biçimlilik, bu bölümde incelenen bir diğer kavramdır. Aynı işlevin farklı şekillerde uygulanabilmesini ifade eden çok biçimlilik kavramının C# dilinde çok çeşitli biçimlerde gerçekleştirilebileceği örnekler üzerinde açıklanmıştır.




Kaynakça
Brett McLaughlin, Gary Pollice, David West, Head First Object-Oriented Analysis and Design, 2006

Jack Purdum, Beginning Object–Oriented Programming with C#, 2012

Fahrettin Erdinç, C# ile Nesne Tabanlı Programlama, 2021

Dr.Metin Bilgin, Murat Eser, C# ile Nesne Tabanlı Programlama, 2021

Dan Clark, Beginning C# Object-Oriented Programming, 2013

Dr. Ahmet Ali SÜZEN / Dr. Kıyas KAYAALP / Mehmet Ali ŞİMŞEK, C# Çözümlü Bankası, 2022

NESNEYE YÖNELİK PROGRAMLAMA
8. Sınıf Hiyerarşisine İlişkin Kavramlar
Soru 1:
C# dilinde sınıf hiyerarşisine katkıda bulunan ve bir sınıfın, başka bir sınıfın tüm özelliklerini ve metotlarını miras alarak yeni bir sınıf oluşturmasına ne denir?

(Çoktan Seçmeli)


Arayüz (Interface)


Mühürlü Sınıf (Sealed class)


Sabit Sınıf (Static class)


Soyut Sınıf (Abstract class)


Kalıtım (Inheritance)



Soru 2:
Bir sınıfın birden fazla sınıftan miras almasına ne denir?

(Çoktan Seçmeli)


Kapsülleme (Encapsulation)


Çok Biçimlilik (Polymorphism)


Soyutlama (Abstraction)


Çoklu Kalıtım (Multiple inheritance)


Metot Aşırı Yükleme (Method overriding)



Soru 3:
C#'ta bir sınıfın başka bir sınıftan kalıtım alabilmesi için kullanılan anahtar kelime/karakter hangisidir?

(Çoktan Seçmeli)


: (iki nokta üst üste)


parent


extend


. (nokta)


base



Soru 4:
C#'ta kalıtım ile ilgili verilen bilgilerden hangisi doğru değildir?

(Çoktan Seçmeli)


Bir sınıf, yalnızca tek bir üst sınıftan kalıtım alabilir.


Kalıtım, sınıflar arasında "has-a" ilişkisini ifade eder.


Kalıtım, sınıflar arasında "is-a" ilişkisini ifade eder.


Bir sınıf, birden fazla arayüzü uygulayabilir.


Kalıtım, bir sınıfın diğer sınıfların üyelerine erişimini sağlar.



Soru 5:
C#'ta kalıtımın temel avantajlarından biri aşağıdakilerden hangisidir?

(Çoktan Seçmeli)


Soyut metotları geçersiz kılma imkânı sağlar.


Sınıfın erişim belirleyicisini değiştirir.


Kod tekrarını önler ve kodun yeniden kullanılabilirliğini artırır.


Sınıfın statik üyelerini miras almayı sağlar.


Birden fazla kalıtım aldığında sınıfın performansını artırır.



Soru 6:
Mühürlü (sealed) bir sınıfın tercih edildiği durumlar neler olabilir?

(Çoktan Seçmeli)


Sınıfın başka sınıflara kalıtım vermesi istenmediğinde.


Sınıfın içerdiği üyelerin gizli (private) olması istendiğinde.


Sınıfın yalnızca bir nesnesinin oluşturulabilmesi istendiğinde.


Sınıf soyut (abstract) sınıflarla ilişkili olduğunda.


Sınıfın tüm üyelerinin statik (static) olmasını istediğinde.



Soru 7:
Bileşim (composition) ile kalıtım (inheritance) arasındaki temel fark nedir?

(Çoktan Seçmeli)


Bileşim, bir sınıfın tüm üyelerini miras aldığı sınıftır, kalıtım ise sadece belirli üyelerin miras alındığı sınıftır.


Bileşim, yalnızca aynı derlemedeki sınıflar arasında gerçekleşirken, kalıtım farklı derlemelerdeki sınıflar arasında da gerçekleşebilir.


Bileşim, sınıflar arasında "has-a" ilişkisini ifade ederken, kalıtım "is-a" ilişkisini ifade eder.


Bileşim, soyut (abstract) sınıflar arasında gerçekleşirken, kalıtım somut sınıflar arasında gerçekleşir.


Bileşim, sınıfların türetilme sürecine, kalıtım ise sınıfların içeriklerine odaklanır.



Soru 8:
Aşağıdaki kod parçası hangi ilişkiyi ifade eder?



(Çoktan Seçmeli)


Araba sınıfı, Motor sınıfından kalıtım alır.


Araba sınıfı, Motor sınıfını miras alır.


Araba sınıfı, Motor sınıfı ile aynı derlemede yer alır.


Araba sınıfı, Motor sınıfını soyut (abstract) bir sınıf olarak kullanır.


Araba sınıfı, Motor sınıfının bir üyesidir (bileşim).



Soru 9:
Aşağıdaki metot tanımlamalarından hangisi çok biçimlilik örneğidir?

(Çoktan Seçmeli)


















Soru 10:
Çok biçimlilik sayesinde, nesne yönelimli programlamada aşağıdakilerden hangisi sağlanır?

(Çoktan Seçmeli)


Kodun daha hızlı çalışmasını sağlar.


Kodun daha az bellek tüketmesini sağlar.


Farklı sınıflar arasında "is-a" ilişkisini ifade eder.


Birden fazla sınıfın aynı ismi taşıyan metotlarını çağırma imkânı sağlar.


Sınıflar arasında "has-a" ilişkisini ifade eder.

NESNEYE YÖNELİK PROGRAMLAMA
9. Operatör Aşırı Yükleme
Soru 1:
Aşağıdaki operatörlerden hangisi, sağına ve soluna aldığı iki değer üzerinde mantıksal VE işlemi gerçekleştirir?

(Çoktan Seçmeli)


&


||


&&


|


!



Soru 2:
C#'ta hangi operatör, bir değeri belirtilen sayı kadar sola kaydırır (left shift)?

(Çoktan Seçmeli)


<<


>>


&


|


+



Soru 3:
Aşağıdaki operatörlerden hangisi, bir değişkenin değerini 1 artırmak için kullanılır?

(Çoktan Seçmeli)


+


--


+=


-=


++



Soru 4:
C#'ta hangi operatör, bir değişkenin değerini bir başka değişkenin değeriyle çarpar ve sonucu ilk değişkene atar?

(Çoktan Seçmeli)


=


==


+=


*=


*



Soru 5:
Aşağıdaki kod parçası çalıştığına ekran çıktısı ne olur?



(Çoktan Seçmeli)


True


obj adlı değişkenin string’e dönüşüm işlemi başarılı ise ekrana “Dönüşüm başarılı.” değilse “Dönüşüm başarısız. ” yazar


null


Dönüşüm başarısız...


obj adlı değişkenin int’a dönüşüm işlemi başarılı ise ekrana “Dönüşüm başarısız.” değilse “Dönüşüm başarılı. ” yazar



Soru 6:
Aşağıdaki kod parçasının birebir aynı işlevini yerine getiren kod satırları hangisinde doğru verilmiştir?



(Çoktan Seçmeli)


















Soru 7:
Soluna yazıldığı değişkenin bellekte saklandığı adresi almak için kullanılan operatör aşağıdakilerden hangisidir?

(Çoktan Seçmeli)


|


&


&&


||


*



Soru 8:
Bir kod bloğu içinde yapılacak işlemlerde taşma olup olmadığını kontrol etmek için kullanılan operatör aşağıdakilerden hangisidir?

(Çoktan Seçmeli)


sizeof


new


checked


as


is



Soru 9:
Hangi operatör için herhangi bir koşul olmadan aşırı yükleme uygulanabilir?

(Çoktan Seçmeli)


+


&&


||


==


>



Soru 10:
Operatör overloading yapılan metotların dönüş türü ne olmalıdır?

(Çoktan Seçmeli)


void


int


string


bool


isteğe bağlı olarak belirlenebilir
