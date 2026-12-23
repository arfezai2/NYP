NESNEYE YÖNELİK PROGRAMLAMA
6. Sınıflar ve Nesneler
6. Sınıflar ve Nesneler



Özlü Söz
"En iyi performans arttırımı, çalışmayan durumdan çalışır duruma getirmektir. "

- John Ousterhout




Kazanımlar
Sınıf ve Nesne kavramlarını öğrenir.
Yapıcı ve Yıkıcı Metotlar hakkında bilgi sahibi olur.
Erişim Belirteçlerini ve kullanım amaçlarını öğrenir.
this Anahtar sözcüğünün kullanımını öğrenir.
Set ve Get Anahtar sözcükleri ile nasıl kullanıldıklarını öğrenir.

Birlikte Düşünelim
Sınıf ve Nesne nedir? Aralarında nasıl bir ilişki vardır?
Yapıcı ve Yıkıcı Metot Nedir? Nasıl kullanılır?
Erişim Belirteçleri nelerdir? Ne işe yarar?
this anahtar sözcüğü ne için kullanılır ?
set ve get anahtar sözcükleri ne işe yarar ?



Başlamadan Önce
Sınıflar ve nesneler, C# dilinde Nesneye Yönelik Programlamanın temel yapı taşlarıdır. Bir sınıf, bir nesnenin şablonudur. Sınıflar, bir nesnenin özelliklerini (alanlar) ve davranışlarını (metotlar) tanımlar. Nesneler ise sınıflardan türetilmiş örneklerdir ve gerçek dünya nesnelerini temsil ederler.

Bir sınıftan nesne türetirken otomatik olarak çalışan ve sınıfın başlangıç durumunu ayarlamak için kullanılan özel metotlara "Yapıcı Metot" denir. Bir sınıftan oluşturulan nesne örneği artık kullanılmayacağı zaman otomatik olarak çağrılan özel metoda ise “Yıkıcı Metot” adı verilir.

Sınıf üyelerinin diğer kod bloklarından erişilebilirlik düzeyini belirlemek için erişim belirteçleri kullanılır. Bu belirteçler, sınıfın içindeki üyelere ve diğer sınıflardan erişimi düzenlemek için kullanılır.



6.1. Sınıf (Class) Ve Nesne (Instance)
Nesneye yönelik programlama, çözülmesi istenen problemi çeşitli parçalara ayırıp her bir parça arasındaki ilişkiyi gerçeğine uygun şekilde modelleme tekniğine dayanmaktadır. Burada sözünü ettiğimiz her bir parça birer nesne olarak ele alınır. Nesne (Instance) ise soyut bir veri tipi olan Sınıfın (Class) somut halidir. Sınıf ve Nesne, Nesneye Yönelik Programlama yaklaşımının temel taşlarını oluştururlar.

Sınıf, C# dili ile programlamada bir veri yapısını ve bu veri yapısına ait davranışları (metotlar) tanımlayan ve bir nesnenin oluşturulması için kullanılan şablondur. Genellikle nesnelerin özelliklerini (alanlar) ve bu özellikler üzerinde işlem yapan davranışları (metotlar) içerirler. Bu sayede benzer özelliklere sahip nesneleri oluşturmak ve yönetmek için kullanılırlar.

C#'ta sınıf classanahtar sözcüğü ile tanımlanır ve genel formu şu şekildedir:

 

Burada:

SinifAdi: Sınıfın ismini belirtir ve genellikle büyük harfle başlar.

Alanlar: Sınıfın özelliklerini (veri alanlarını) temsil eder. Bu alanlar, sınıfın durumunu saklamak için kullanılır ve farklı veri tiplerine sahip olabilirler.

Metotlar: Sınıfın davranışlarını ve işlemlerini temsil eder. Metotlar, sınıfın özelliklerine erişebilir ve bu özellikler üzerinde işlemler yapabilirler. Metotlar değer döndürebilir veya döndürmeyebilirler.

Sınıflar, nesnelerin oluşturulması için bir şablon sağlarlar. Nesneler, sınıfın özelliklerini ve davranışlarını taşıyan örneklerdir. Bir sınıftan nesne oluşturmak için newanahtar sözcüğü kullanılır:

SinifAdi nesneAdi = newSinifAdi();

Yukarıdaki örnekte, SinifAdisınıfından bir nesne oluşturduk ve bu nesneyi nesneAdi adlı değişkene atadık. Artık nesneAdi üzerinden sınıfın özelliklerine ve metotlarına erişebiliriz:

nesneAdi.AlanAdi1 = deger; // Alan değerine erişim ve atama

nesneAdi.MetotAdi1(); // Metodu çağırma

Sınıflar, C#'ta modüler ve organize bir kod yazma imkânı sunar. Nesne yönelimli programlama sayesinde büyük ve karmaşık projeler daha anlaşılır, bakımı kolay ve daha esnek hale gelir. Sınıflar, nesne tabanlı modellemeyi gerçekleştirmek için önemli bir yapıdır ve modern C# uygulamalarının temel yapı taşlarından birini oluştururlar.

new anahtar sözcüğü kullanılarak bir sınıftan birden fazla nesne yaratılabilir. Bunu aşağıdaki görselde verilen örnek üzerinde anlatalım.

Resim 7. Sınıf ve Nesneler

 

Buradaki örnekte, "Araba" adında, Marka, Model, Yil ve Renk gibi özellikleri ile "Calistir()" ve "Durdur()" adında iki metodu olan bir sınıf tanımlanmıştır. Sınıf sadece soyut bir şablondur özelliklerini ve metotlarını kullanabilmek için bu yapıdan nesne türetmemiz gerekir.

Bu noktada sınıfları yapılara (stuct) benzetebiliriz. Hatırlayalım yapılar, birden fazla özelliği tek isim altında topladığımız veri türleri idi. Sınıflar da oradaki verileri tutan özelliklere ek olarak metotlar da bulunmaktadır.

Yukarıdaki örnek kodlar, "Araba" sınıfından 3 farklı nesne oluşturur ve "Araba1", "Araba2", "Araba3" adında birer değişkene atar. Daha sonra bu değişkenler aracılığıyla nesne özelliklerine ve metotlarına erişebiliriz. Burada özellikler ve metotlara erişmek için (.) karakterini kullandığımıza dikkat edelim.

Aşağıdaki kod satırları ile Araba1 adlı nesnenin özelliklerini ekrana yazdırıyoruz.

Console.WriteLine("1. Arabanın Özellikleri : ");

Console.WriteLine("Marka : {0}\nModel : {1}\nYil : {2}\nRenk : {3}", Araba1.Marka, Araba1.Model, Araba1.Yil, Araba1.Renk);

Console.ReadKey();

Aşağıdaki iki satır da Araba1 nesnesinin Metotlarını çağırıp çalıştırılmasını sağlamaktadır.

Araba1.Calistir();

Araba1.Durdur();

Tüm bu kodları bir araya getirip oluşturduğumuz programın kodları aşağıda paylaşılmıştır.

 

 

Bu programın ekran çıktısı aşağıdaki gibi olacaktır.

Nesneler, verileri depolamanın yanı sıra, özellikleri ve davranışları sayesinde belirli işlemleri gerçekleştirebilme yeteneği sağlar. C# dilinde nesne yönelimli programlama kullanmak, büyük ve karmaşık projelerin geliştirilmesini daha organize ve anlaşılır hale getirir.

6.2. Yapıcı Metotlar (Constructors)
C#'ta bir sınıftan nesne türetirken otomatik olarak çalışan ve sınıfın başlangıç durumunu ayarlamak için kullanılan özel metotlara "Yapıcı Metot (Constructor)" denir. Yapıcı Metotların adı sınıfın adıyla aynıdır ve geri dönüş değeri yoktur. Bu metotlar, nesne oluşturulduğunda otomatik olarak çağrılır ve sınıfın alanlarını veya diğer başlangıç değerlerini ayarlamak için kullanılır.

C#'ta bir sınıfın birden fazla yapıcı metodu olabilir. Bu duruma "yapıcı metot aşırı yüklemesi (Constructor Overloading)" denir. Farklı sayıda parametre alan yapıcı metotlar sayesinde kullanıcılar, farklı şekillerde nesne oluşturabilirler.

Bir sınıfın constructor'ı şu şekilde tanımlanır:

 

Yukarıdaki örnek, "SinifAdi" adında bir sınıfı temsil eder ve iki farklı yapıcı metot tanımlar. İlk yapıcı metot parametre almadan nesne oluşturulduğunda çalışır ve sınıfın alanlarını başlangıç değerleriyle ayarlar. İkinci yapıcı metot ise iki parametre alır ve bu parametrelerle nesne oluşturulduğunda çalışarak sınıfın alanlarını parametrelerle belirtilen değerlerle ayarlar.

Yapıcı metotlar genellikle nesne oluşturulduğunda otomatik olarak çağrılırlar ve sınıfın doğru bir şekilde başlatılmasına yardımcı olurlar. Bu sayede nesne başlangıç değerlerine sahip olur ve uygulamanın diğer kısımlarında sorunsuz bir şekilde kullanılabilir. Yapıcı metotlar, C#'ta sınıf yapısının önemli bir bileşenidir ve nesne yönelimli programlama paradigmasında başlangıç durumunun düzenlenmesine katkı sağlarlar.

6.3. Yıkıcı Metotlar(Destructors)
C#'ta yıkıcı metotlar, bir sınıftan oluşturulan nesne örneği (instance) artık kullanılmayacağı zaman otomatik olarak çağrılan özel metotlardır. Yıkıcı metotlar, sınıfın bellekten atılması (garbage collection) işlemi sırasında çalıştırılır ve nesne ile ilişkili kaynakların serbest bırakılması veya temizlenmesi için kullanılır. Bu işlemler genellikle nesnenin ömrü sona erdiğinde veya kullanılmayı bıraktığında gerçekleştirilir.

C#'ta yıkıcı metotlar, sınıf içinde tanımlanan ve geri dönüş türü olmayan özel bir metottur. Yıkıcı metotlar, sınıfın adı ile aynıdır, ancak önlerine "~" (tilde) sembolü eklenerek tanımlanırlar. Sadece bir yıkıcı metot bir sınıfa atanabilir ve bu yıkıcı metotlar parametre almazlar.

Aşağıda bir örnek ile yıkıcı metot tanımını gösterelim:

Yukarıdaki örnekte, "SinifAdi" adında bir sınıfı temsil ederken hem bir yapıcı metot hem de bir yıkıcı metot tanımlanmıştır. Yapıcı metot nesne oluşturulduğunda çalışırken, yıkıcı metot nesne bellekten atıldığında çalışır ve nesne ile ilişkilendirilmiş olan kaynakları temizlemek ve serbest bırakmak için kullanılabilir.

Yıkıcı metotlar genellikle direkt olarak çağrılmazlar. Bunun yerine, nesnenin ömrü sona erdiğinde .NET Framework tarafından otomatik olarak çağrılırlar. Örneğin, nesne artık etkin olarak kullanılmıyorsa ve bellekten atılması gerekiyorsa, yıkıcı metot bu işlem sırasında çalıştırılır.

Yıkıcı metotlar, sınıfın bazı temizlik işlemlerini yapmak için önemli bir araçtır ve özellikle nesne ile ilişkilendirilmiş kaynakları serbest bırakmak için kullanılırlar.

Aşağıda, yapıcı (constructor) ve yıkıcı (destructor) metotların kullanıldığı basit bir C# uygulaması örneği bulunmaktadır. Bu örnek, "Kedi" adında bir sınıfı temsil eder ve yapıcı ve yıkıcı metotlar ile kedinin yaşam döngüsünü simüle eder. Ekran çıktısı aşağıdaki gibi olacaktır.

 

6.4. Erişim Belirteçleri (Access Modifiers)
C#'ta erişim belirteçleri (access modifiers), sınıf üyelerinin (alanlar, metotlar, özellikler, vb.) diğer kod bloklarından erişilebilirlik düzeyini belirlemek için kullanılır. Bu belirteçler, sınıfın içindeki üyelere ve diğer sınıflardan erişime izin vermek veya erişimi kısıtlamak için kullanılır. C#'ta beş farklı erişim belirteci bulunmaktadır:

1. public: "public" erişim belirteci, üyeye tüm kod bloklarından erişime izin verir. Yani, üye halka açıktır ve başka sınıflardan, hatta diğer projelerden bile erişilebilir.

2. private: "private" erişim belirteci, üyeye sadece kendi sınıfı içinden erişime izin verir. Diğer sınıflardan veya kod bloklarından erişim engellenir (varsayılan erişim belirtecidir, sınıf üyeleri tanımlanırken erişim belirteci belirtilmezse "private" olarak kabul edilir).

 

3. protected: "protected" erişim belirteci, üyeye kendi sınıfı ve bu sınıftan türetilen alt sınıflardan erişime izin verir.

4. internal: "internal" erişim belirteci, üyeye sadece aynı derleme (assembly) içindeki diğer sınıflardan erişime izin verir. Farklı derlemelerdeki (assembly) kodlar bu üyelere erişemez.

 

5. protected internal: "protected internal" erişim belirteci, "protected" ve "internal" erişim belirtecini birleştirir. Bu durumda, aynı derleme içindeki diğer sınıflardan ve alt sınıflardan erişime izin verir.

Erişim belirtecini, sınıf üyelerinin uygun şekilde erişilebilirliğini sağlamak ve kodun daha güvenli ve esnek olmasını sağlamak için dikkatli bir şekilde kullanmak önemlidir. Bu belirteçler, sınıf yapısının diğer kodlarla nasıl etkileşime geçeceğini belirlemeye yardımcı olur.

6.5. This Anahtar Sözcüğü
C# dilinde "this" anahtar sözcüğü, bir sınıf içinde bulunan bir metot veya özellik tarafından sınıfın kendisine referans vermek için kullanılır. Başka bir deyişle, "this" anahtar sözcüğü, mevcut nesneye erişmek için kullanılır ve bu nesneye ait alanlara, metotlara ve diğer özelliklere erişim sağlar.

"this" anahtar sözcüğü, sınıf içinde örnekleme anlamında kullanılan "self" veya "this" gibi anahtar kelimelerin karşılığıdır. C#'ta sınıf içinde "this" kullanımı, nesne örneği ile sınıfın alanlarını ve metotlarını birbirinden ayırmak için önemlidir.

"this" anahtar sözcüğünü kullanmak için iki ana durum vardır:

1. Alanlara erişim:

 

Yukarıdaki örnek, "Kedi" adında bir sınıfı temsil eder. "IsimAta" metodu, parametre olarak aldığı değeri "Isim" adlı sınıf alanına atar. "IsimGetir" metodu ise "Isim" alanının değerini döndürür. "this" anahtar sözcüğü, sınıfın alanı ile metodun parametresi arasındaki farkı belirtir ve doğru alanın hedeflenmesini sağlar.

2. Çakışan isimlerde kullanım:

Yukarıdaki örnek, bir sınıfın yapıcı (constructor) metodu olan "Kedi"yi temsil eder. Bu sınıfın bir alanı (Isim) ve yapıcı metodu vardır. Yapıcı metot, parametre olarak aldığı "isim" değerini sınıfın "Isim" adlı alanına atar. "this" anahtar sözcüğü, çakışan isimler arasındaki farkı belirler ve doğru alana erişim sağlar.

"this" anahtar sözcüğünün kullanımı, sınıf içindeki alanlar ve metotlar arasındaki ayrımı sağlamak için oldukça önemlidir. Bu sayede, sınıf içindeki değişkenlerle dışarıdan gelen değerler veya metot parametreleri arasındaki çakışmalar önlenmiş olur.

6.6. Set Ve Get Anahtar Sözcükleri
C#'ta "get" ve "set" anahtar sözcükleri, sınıf içindeki özelliklere erişim ve değer atama işlemlerini düzenlemek için kullanılır. "get" anahtar sözcüğü, özelliğin değerini döndürmek için kullanılırken, "set" anahtar sözcüğü, özelliğe değer atamak için kullanılır. Bu iki anahtar sözcük, nesneye yönelik programlama kavramlarına (özellikle kapsülleme özelliğine) uygun bir şekilde, sınıfın durumunu ve erişimi kontrol etmeye yardımcı olur.

Özellikler, sınıf içindeki alanları (fields) dışarıya açmak ve bu alanlara erişimi kontrol etmek için kullanılır. Eğer bir sınıfın alanlarını doğrudan erişime açarsak, ileride bu alanların davranışlarını değiştirmek veya erişimi kısıtlamak zor olabilir. Bu nedenle, C# dilinde özellikler kullanılarak daha esnek ve düzenli bir kod yazılabilir.

C#'ta get ve set anahtar sözcüklerini kullanarak bir özellik tanımlama şu şekildedir:

 

Yukarıdaki örnek, "OrnekSinif" adında bir sınıfı temsil eder ve "OzellikAdi" adlı bir özelliğe sahiptir. Bu özellik, "alanDegisken" adında bir özel alanı (field) temsil eder. "get" bloğu, özelliğin değerini döndürür ve "set" bloğu, özelliğe yeni bir değer ataması yapar.

Özelliğe erişmek veya değer atamak için şu şekilde kullanabiliriz:

Bu şekilde, sınıfın özelliklerine get ve set anahtar sözcükleriyle erişim kontrolü sağlanarak daha esnek ve güvenli bir yapı elde edilmiş olur.

Aşağıda 1’den 100’ kadar olan sayıların toplamını get ve set metotlarını kullanarak hesaplayan ve ekrana yazdıran örnek programın kodları paylaşılmıştır.

 

Programın ekran çıktısı şu şekilde olacaktır.

Set ve get anahtar sözcüklerinde erişim belirteçlerini kullanırken dikkat edilmesi gereken bazı önemli noktalar şunlardır:

Erişim Belirteçlerinin Doğru Kullanımı: Set ve get anahtar sözcükleriyle birlikte erişim belirteçlerini kullanırken, doğru erişim düzeyini seçmek önemlidir. Sınıfın gereksinimlerine ve tasarımına uygun olan uygun erişim belirteçlerini kullanmak, kodun daha güvenli ve esnek olmasını sağlar.
Alanların Erişim Kontrolü: Set ve get anahtar sözcüklerini kullanarak özellikleri tanımlarken, dikkatli bir şekilde düşünmek ve doğru erişim kontrolünü sağlamak önemlidir. Özelliklerin sadece gerekli olduğu yerlerde dışarıya açılması, kodun daha iyi korunmasına yardımcı olur.
İsim Çakışmaları: Bir özellikle aynı ada sahip bir alan varsa, alanın değeri doğrudan özelliğe atanacak ve özellik tarafından işlenmeden geçecektir. Bu durumu engellemek için, özellikleri farklı bir isimle veya _ başlangıcıyla tanımlamak genellikle iyi bir uygulamadır.
Readonly Özellikler: Sadece get metodu olan "readonly" özellikler, sadece değer okunmasına izin verir, değer atanmasına izin vermez. Bu tür özellikler, sadece okunabilir veriler için kullanılır ve doğru bir durum kontrolü yapılmasını sağlar.
Özelliklerin Tutarsız Duruma Düşmemesi: Özelliklerin değeri, birbirleriyle tutarsız olmamalıdır. Yani, bir özellik, diğer özelliklerin değerine bağlı olarak mantıksız bir duruma düşmemelidir.
Performans Etkisi: Set ve get metotları, her çağrıldığında bir işlem yapar. Dolayısıyla, sıkça çağrılan set ve get metotları performansı etkileyebilir. Performans kritik kodlarda bu durum dikkate alınmalı ve gereksiz metot çağrılarından kaçınılmalıdır.
"public" Set Metotlarına Dikkat: Set metotlarını "public" olarak tanımlamak, özelliğin değerini istediği gibi atama riski yaratır. Kontrolsüz erişimlerden kaçınmak için özellikle kontrollü set metotları kullanmak daha güvenlidir.
Yukarıdaki dikkat edilmesi gereken noktalar, kodun daha düzenli, güvenli ve etkili olmasına yardımcı olur. İyi bir yazılım tasarımı, doğru erişim belirteçlerinin ve özelliklerin seçimiyle başlar.




Bölüm Özeti
Sınıflar ve nesneler Nesneye Yönelik Programlamanın temel yapı taşlarıdır ve kodun daha düzenli, anlaşılır ve sürdürülebilir olmasını sağlamaktadır. Sınıflar, bir nesnenin şablonudur ve nesnenin özelliklerini ve davranışlarını tanımlar.

Bir sınıftan türetilen nesnenin başlangıç durumunu ayarlamak için Yapıcı Metotlar kullanılır. Yapıcı metotlar, nesne oluşturulduğunda otomatik olarak çalışır ve nesnenin ilk değerlerini ayarlar. Ayrıca, farklı parametrelerle birden fazla yapıcı metot tanımlanabilir yani yapıcı metotlar aşırı yüklenebilir.

Bir nesneye artık ihtiyaç kalmadığında yani artık kullanılmayacağı zaman otomatik olarak çağrılan özel metoda Yıkıcı Metot denir. Yıkıcı metotlar, nesne yok edildiğinde, kaynakları serbest bırakmak için kullanılır. Bu sayede, gereksiz bellek kullanımı önlenmiş ve programın daha verimli çalışması sağlanmış olur.

Sınıf üyelerinin diğer kod bloklarından erişilebilirlik düzeyini belirlemek için erişim belirteçleri kullanılır. C# dilinde yaygın olarak kullanılan erişim belirteçleri public, private, protected ve internal’dır. Erişim belirteçleri, sınıfların kapsülleme prensiplerine uygun bir şekilde tasarlanmasını sağlar ve kodun güvenliğini ve düzenini artırır.

Bu bölümde yukarıda sözü edilen konulara ek olarak this, set ve get anahtar sözcükleri hakkında bilgi verilmiş, nasıl ve ne amaçla kullanıldıkları da açıklanmıştır.




Kaynakça
Brett McLaughlin, Gary Pollice, David West, Head First Object-Oriented Analysis and Design, 2006

Jack Purdum, Beginning Object–Oriented Programming with C#, 2012

Fahrettin Erdinç, C# ile Nesne Tabanlı Programlama, 2021

Dr.Metin Bilgin, Murat Eser, C# ile Nesne Tabanlı Programlama, 2021

Dan Clark, Beginning C# Object-Oriented Programming, 2013

Dr. Ahmet Ali SÜZEN / Dr. Kıyas KAYAALP / Mehmet Ali ŞİMŞEK, C# Çözümlü Bankası, 2022

NESNEYE YÖNELİK PROGRAMLAMA
6. Sınıflar ve Nesneler
Soru 1:
Aşağıdakilerden hangisi C#'ta bir sınıfın temel yapısını oluşturan üye türlerinden biridir?

(Çoktan Seçmeli)


Metot


Nesne


Değişken


Dizi


Pointer



Soru 2:
C#'ta bir sınıfın birden fazla nesnesini oluşturmak için hangi anahtar kelimeyi kullanırız?

(Çoktan Seçmeli)


this


static


base


new


class



Soru 3:
Aşağıdakilerden hangisi C#'ta nesneye yönelik programlamanın temel özelliklerinden biri değildir?

(Çoktan Seçmeli)


Kalıtım (inheritance)


Polimorfizm (polymorphism)


Soyutlama (abstraction)


Kapsülleme (encapsulation)


Konsol programlama



Soru 4:
Aşağıdakilerden hangisi doğru bir nesne oluşturma işlemidir?

(Çoktan Seçmeli)


nesne = MyClass.create();


create nesne MyClass;


MyClass nesne = new MyClass();


MyClass nesne = create new();


MyClass nesne = create MyClass();



Soru 5:
Yapıcı metotlar aşağıdakilerden hangi durumlarda çağrılır?

(Çoktan Seçmeli)


Nesne yok edilirken (silinirken)


Nesne oluşturulurken


Nesnenin özellikleri değiştirildiğinde


Metot çağrıldığında


Dizilerle çalışırken



Soru 6:
Bir sınıf içinde birden fazla yapıcı metot tanımlamak mümkündür. Buna ne ad verilir?

(Çoktan Seçmeli)


İç içe yapıcı metotlar


Çok biçimlilik (polymorphism)


Yapıcı metot mirası (constructor inheritance)


Yapıcı metot aşırı yüklemesi (constructor overloading)


Sınıf metotları (class methods)



Soru 7:
C#'ta yıkıcı metotlar hangi amaçla kullanılır?

(Çoktan Seçmeli)


Nesne oluşturma işlemleri için


Bellekten nesnelerin serbest bırakılması ve kaynakların temizlenmesi için


Nesnelerin özelliklerini değiştirmek için


Nesnelerin kopyalarını oluşturmak için


Sınıf içinde metot çağrıları yapmak için



Soru 8:
C#'ta erişim belirteçleri hangi amaca hizmet eder?

(Çoktan Seçmeli)


Kodun hızını artırmak için


Bellek yönetimi için


Kullanıcı arayüzü elemanlarını yönetmek için


Döngülerin çalışma süresini azaltmak için


Sınıf içindeki değişken ve metotlara erişim düzeyini kontrol etmek için



Soru 9:
C#'ta "this" anahtar sözcüğü hangi amaçla kullanılır?

(Çoktan Seçmeli)


Sınıf içindeki diğer metotlara ve değişkenlere erişimi sağlamak için


Mevcut nesneyi silmek için


Bir metotun geri dönüş değerini belirtmek için


Bir sınıfı kalıtmak için


Bir nesne oluşturmak için



Soru 10:
C#'ta set ve get metotları aşağıdaki nesne yönetim prensiplerinden hangisine uygun olarak kullanılır?

(Çoktan Seçmeli)


Kalıtım (inheritance)


Polimorfizm (polymorphism)


Kapsülleme (encapsulation)


Soyutlama (abstraction)


Çok biçimlilik (overloading)
