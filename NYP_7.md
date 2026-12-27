NESNEYE YÖNELİK PROGRAMLAMA
7. Sınıf Yapısına İlişkin Kavramlar
7. Sınıf Yapısına İlişkin Kavramlar



Özlü Söz
 
"Nesne yönelimli programlama, kodu organize hale getirirken, gerçek dünyayı daha iyi modellememizi sağlar."

- Grady Booch

 

 


Kazanımlar
Nesneye Yönelik Programlamada sınıf yapısına dair kavramlar hakkında genel bilgi edinir.
Soyutlama kavramını, neden ve nasıl kullanıldığını öğrenir.
Soyut Sınıflar hakkında bilgi edinir.
Arayüzler hakkında bilgi sahibi olur.
Kapsülleme nedir, neden ve nasıl kullanıldığını öğrenir.

Birlikte Düşünelim
Nesneye Yönelik Programlamada Sınıf Yapısına dair kavramlar nelerdir?
Soyutlama nedir? Hangi alt başlıklarda incelenir?
Kapsülleme Nedir? Neden kullanılır?



Başlamadan Önce
 
Nesneye Yönelik Programlama kavramlarını sınıf yapısına ilişkin kavramlar ve sınıf hiyerarşisine ilişkin kavramlar olmak üzere iki ayrı başlıkta incelemek uygun olacaktır. Bu bölümde sınıf yapısına ilişkin kavramlar üzerinde durulacak olup bunlardan ilki soyutlama (abstraction) kavramıdır.

Soyutlama, nesneye yönelik programlamada en temel kavramlardan biri olup karmaşık bir sistemi basit ve anlaşılır bir şekilde modellemeyi sağlar. Bir nesnenin sadece önemli özelliklerini ve davranışlarını vurgulayarak gereksiz ayrıntılardan arındırılmasını ifade eder. Soyutlama, Soyut Sınıflar ve Arayüzler olmak üzere iki temel bileşenden oluşur.

Doğrudan örneklendirilemeyen ve içlerinde soyut metotlar bulunan sınıflar Soyut Sınıflar olarak adlandırılır. Soyut metotlar ise gövdesi olmayan, sadece imzası belirtilen metotlardır ve alt sınıflar tarafından uygulanmalıdır. Arayüzler, C#'ta soyut sınıfların tamamlayıcısı olarak kullanılır. Bir arayüz, yalnızca metot ve özellik imzalarını içeren yapılardır; gövdesi yoktur.

Sınıf yapısına ilişkin diğer olan kavram Kapsülleme, bir nesnenin iç yapılarını (alanlar ve metotlar) dış dünyadan gizlemeyi ifade eder. Böylece, nesnenin iç yapısına sadece belirlenmiş erişim yöntemleriyle erişilebilir ve doğrudan manipüle edilmesi engellenir.

 

 

7.1. Soyutlama (Abstraction)
Soyutlama Nesneye Yönelik Yaklaşımın temel kavramlarından biri olup karmaşıklığı yönetmek için kullanılır. Nesnenin diğer tüm nesne türlerinden ayıran temel özelliklerini belirtir, böylece izleyicinin bakış açısından açıkça tanımlanmış bir kavramsal sınır sağlar. Nesneye yönelik programlamada, ayırma, ayrıntıları tanımlamaktan ziyade sınıflar veya yöntemler için temel görevleri tanımlamak anlamına gelir. Temel olarak, problemi çözmek için kullanılan yöntem öncelikle daha genel, daha basit ve soyut olmalıdır.

 

Resim 8. Soyutlama (Abstraction)

Örneğin Bir daire, kare, üçgen tanımlarken bunları soyut olan bir şekilden somut olarak düşünerek bir nesneye çeviririz. Şeklin bir nesneye çevrilmesi işte bu gibi durumlarda OOP yapısına aykırı olacaktır. Çünkü şekil sadece türetmek (somut bir nesneyi oluşturma içindir) ama kendisinden nesne oluşturulması durumunda gereksiz bir sınıf ortaya çıkacaktır.

Gerçek yaşamdan örnek verilecek olursa, bir cep telefonunda olması gereken en temel özellikler olan arama yapma ve mesaj atabilme işlemleri soyutlaştırılabilir. Bu işlemler cep telefonu modelinden veya operatörden bağımsızdır.

 

Örneğimizde soyut bir MobilePhone sınıfı oluşturulmuş bulunmaktadır. Bu abstract sınıfa ait arama yapmak için kullanılan, Calling() ve mesaj gönderebilmek için kullanılan SendSMS() metotları olmak üzere iki tane metot vardır.

Ardından cep telefonu modellerini içeren sınıflar bu abstract sınıftan türetilmiş olup yeni türetilen modele ait sınıflar abstract class’ı kullanmaktadır. Çünkü tüm modeller için, abstract sınıftaki arama yapmak ve mesaj göndermek temel fonksiyonlardır.

C#'ta soyutlama, iki ana bileşenden oluşur:

Soyut Sınıflar
Arayüzler
Abstract anahtar sözcüğü sınıflar ve metotlar için kullanılır.

7.1.1. Soyut Sınıflar (Abstract Classes):
Soyut sınıflar, diğer sınıflar için bir temel oluşturan ve soyut (abstract) olarak işaretlenmiş üye yöntemleri, özellikleri veya olayları içeren sınıflardır. Bu soyut üyelerin gövdeleri soyut sınıfta belirtilmez, yalnızca imzaları tanımlanır. Soyut sınıflar, new anahtar kelimesiyle doğrudan örneklendirilemez ve soyut sınıflardan doğrudan nesneler oluşturulamaz. Bunun yerine, soyut sınıflardan türetilen alt sınıflar, soyut üyelerin gövdelerini sağlamak zorundadır. Bu şekilde, soyut sınıfların alt sınıflar tarafından nasıl tamamlanacağını belirlemesine olanak tanınır.

Örnek bir soyut sınıf:

Soyut Metot (Abstract Method): Sadece soyut sınıf içerisinde kullanılır. Metot içerisine herhangi birşey yazılmaz. Bir soyut sınıf hem soyut metotlara hem de normal metotlara sahip olabilir. Bu önemli bir noktadır.

Şimdi bir örnekle gösterelim.

 

Yukarıda vehicle adında bir abstract class oluşturduk. Bu sınıfın içerisinde bir GetFuel() abstract metodu ve stop() adında değer döndürmeyen normal metot oluşturduk. Şimdi farklı bir sınıf daha oluşturalım.

Abstract metotlar sadece soyut sınıflar (abstract classes) içerisinde kullanılabilirler demiştik. Bu metotlar mirasçı sınıflarda override edilmek zorundadırlar. Yapacakları işlemler override edildikleri sınıfta kodlanmalıdır.

 

C#'ta soyutlama (abstraction), nesne yönelimli programlama (OOP) prensiplerinden biridir ve programcılara bir nesnenin önemli özelliklerini ve davranışlarını vurgulayarak daha karmaşık bir yapıyı basitleştirme ve anlaşılabilir hale getirme olanağı sağlar. Soyutlama, bir nesnenin nasıl kullanıldığını bilerek, nasıl oluşturulduğu veya iç işleyişi hakkında ayrıntılı bilgiye ihtiyaç duymadan onunla etkileşime geçmemizi sağlar.

7.1.2. Arayüzler (Interfaces)
Arayüzler, yalnızca yöntem ve özellik imzalarını içeren, gövdeleri olmayan tamamen soyut yapıdır. Arayüzler, farklı sınıfların belirli davranışları paylaşmasını sağlamak için kullanılır. Bir sınıf birden fazla arayüzü uygulayabilir, böylece çoklu kalıtım benzeri işlemleri gerçekleştirebilir.

Bir interface, yalnızca yöntem ve özellik imzalarını içerir ve herhangi bir gövdeye sahip değildir, yani içerdiği tüm üyeler soyut (abstract) olarak kabul edilir. C#'ta interface tanımlamak için interface anahtar kelimesi kullanılır.

Örnek bir arayüz:

C#'ta Interface kullanmanın temel nedenleri şunlardır:

Soyutlama (Abstraction): Interface'ler, sınıflar arasında ortak davranışları tanımlamak için kullanılabilir. Bir interface, sınıfların nasıl davranması gerektiğini belirler, ancak bu davranışın nasıl gerçekleştirileceği hakkında herhangi bir bilgi vermez. Böylece, farklı sınıflar, aynı interface'i uygulayarak farklı yöntemleri farklı şekillerde gerçekleştirebilir.

Çoklu Kalıtımın Yerine Geçme: C#'ta sınıflar yalnızca bir tek sınıftan türeyebilir (tek taban sınıf). Ancak bir sınıf, birden fazla interface'i uygulayabilir, böylece birden çok davranışı aynı anda kazanabilir. Bu, çoklu kalıtımın avantajlarını sağlayarak sınırlamalardan kaçınmamızı sağlar.

Interface tanımlamak ve kullanmak için aşağıdaki adımlar takip edilir:

1. Interface Tanımlama: Bir interface tanımlamak için interface anahtar kelimesi kullanılır ve içine interface'in sahip olacağı yöntem ve özellikleri belirtiriz. Yöntemler ve özellikler soyut olarak tanımlanır, yani gövdeleri olmaz.

 

2. Interface Uygulama: Bir sınıf, interface tarafından belirtilen davranışları sağlamak için interface'i uygulayabilir. Uygulama için class anahtar kelimesinin yanı sıra iki nokta üst üste ile ayrılmış şekilde interface adı belirtilir.

3. Interface Kullanımı: Bir interface'i uygulayan bir sınıfın örneğini oluşturabilir ve bu örnekle interface içinde tanımlanan yöntemlere ve özelliklere erişebiliriz.

IDosyaIslemleri dosyaIslemleri = new MetinEditoru();

dosyaIslemleri.DosyaAc("ornek.txt");

dosyaIslemleri.DosyaKaydet();

Interface'ler, C# programlamada önemli bir rol oynar ve kodun daha modüler, esnek ve sürdürülebilir olmasını sağlar. Aynı zamanda, C#'ta birçok .NET kütüphanesi ve API'si de interface kullanımına dayanarak tasarlanmıştır, bu nedenle interface kavramını anlamak, .NET programlamada temel bir beceridir.

Genel olarak soyutlama, uygulamanın daha sürdürülebilir, esnek ve değişime açık olmasını sağlar. Çünkü soyutlama, kodu belirli bir uygulamaya sıkıştırmaktan ziyade, daha genel ve anlaşılır bir düzeye çıkarmayı hedefler. Bu sayede, bir nesnenin iç yapısında veya işleyişinde yapılan değişiklikler, dışarıdan onunla etkileşime geçen kodları etkilemez ve sadece soyutlama katmanında yapılacak değişikliklerle sisteminizdeki kodun daha az etkilenmesi sağlanır.

7.2. Kapsülleme (Encapsulation)
C#'ta encapsulation (kapsülleme), nesne yönelimli programlama (OOP) prensiplerinden biridir ve bir sınıfın iç veri ve işlevselliğini sınırlı bir şekilde dış dünyaya açık hale getirmeyi amaçlar. Bu prensip, sınıfların iç detaylarını gizlemeyi ve sadece belirli arayüzlerle etkileşime izin vermeyi sağlar. Böylece, sınıfın iç yapısını değiştirebilir veya güncelleyebilirsiniz, ancak dış dünya ile olan etkileşimler değişmez kalır.

 

Resim 9. Kapsülleme (EncapsulationRes)

Encapsulation, C#'ın birkaç mekanizması aracılığıyla gerçekleştirilir:

Alanlar (Fields) ve Özellikler (Properties): C# sınıflarında, alanlar ve özellikler nesne durumunu tutmak için kullanılan veri üyeleridir. Ancak, alanlara doğrudan erişim, encapsulation ilkesini bozabilir. Bu nedenle, alanların genellikle private olarak tanımlanması ve dışarıdan erişilemez hale getirilmesi tercih edilir. Bunun yerine, dış dünyadan alanlara erişmek ve değer atamak için public erişim belirteçleriyle özellikler (properties) kullanılır. Özellikler, get ve set erişim örnekleri ile veriye erişimi kontrol eder ve veriye güvenli bir şekilde erişimi sağlar.

Yöntemler (Methods): Sınıfın davranışlarını ifade eden işlevlerdir. Yine, encapsulation prensibini göz önünde bulundurarak, sınıfın içindeki işlevler de private olabilir ve dış dünyadan erişilemez. Dışarıya açık olması gereken davranışlar ise public olarak tanımlanır ve sınıfın dışından erişilebilir hale getirilir.

 

Bu şekilde, sınıfın iç yapısı korunur ve sınıfın dışında kullanıcıların yalnızca belirli alanlara ve yöntemlere erişmesine izin verilir. Encapsulation sayesinde kodun güvenliği ve bakımı artar, çünkü iç detayları gizlediğimizde, sınıfın dış dünyayla olan etkileşimi de belirlenmiş ve kontrollü bir şekilde gerçekleşir.




Bölüm Özeti
Nesneye Yönelik Programlamada sınıf yapısına dair kavramlardan soyutlama, en temel kavramlardan biri olup karmaşık bir sistemi basit ve anlaşılır bir şekilde modellemeyi sağlar. Bir nesnenin sadece önemli özelliklerini ve davranışlarını vurgulayarak gereksiz ayrıntılardan arındırılmasını ifade eder. Bu sayede, kodun anlaşılması ve yönetimi kolaylaşır. C#'ta soyutlama, sınıfların ve nesnelerin kullanıcıya sunulan arayüzlerinin tasarımında önemli bir rol oynar.

Soyutlama, Soyut Sınıflar ve Arayüzler olmak üzere iki temel bileşenden oluşur. Soyut sınıflar, alt sınıflar için bir şablon olup temel özellikleri ve davranışları tanımlar. C#'ta soyut sınıflar "abstract" anahtar kelimesi ile tanımlanır.

Arayüzler ise farklı sınıfların aynı arayüzü uygulayarak benzer işlevselliği sunmasını sağlar. Bu sayede, bir nesnenin birden fazla arayüzü uygulayabilmesine olanak tanır ve çoklu kalıtımın sorunlarını ortadan kaldırır. C#'ta arayüzler "interface" anahtar kelimesi ile tanımlanır.

Sınıf yapısına dair diğer kavram olan kapsülleme, C#'ta erişim belirteçleri (access modifiers) kullanarak sağlanır ve sınıfın verileri ile davranışları korunmuş olur.

Bu kavramları anlamak ve doğru bir şekilde uygulamak, kodunuzun kalitesini ve yönetilebilirliğini artıracaktır. Nesne tabanlı programlamayı kullanarak daha modüler, anlaşılır ve bakımı kolay kodlar yazabilirsiniz.

 


Kaynakça
Brett McLaughlin, Gary Pollice, David West, Head First Object-Oriented Analysis and Design, 2006

Jack Purdum, Beginning Object–Oriented Programming with C#, 2012

Fahrettin Erdinç, C# ile Nesne Tabanlı Programlama, 2021

Dr.Metin Bilgin, Murat Eser, C# ile Nesne Tabanlı Programlama, 2021

Dan Clark, Beginning C# Object-Oriented Programming, 2013

Dr. Ahmet Ali SÜZEN / Dr. Kıyas KAYAALP / Mehmet Ali ŞİMŞEK, C# Çözümlü Bankası, 2022

https://www.w3schools.com/cs/

Erişim Tatrihi: 25.04.2023

https://www.kodkampusu.com/csharp-abstraction-soyutlama-nedir/

Erişim Tatrihi: 25.04.2023

 NESNEYE YÖNELİK PROGRAMLAMA
7. Sınıf Yapısına İlişkin Kavramlar
Soru 1:
Soyutlama (abstraction), nesne yönelimli programlamada aşağıdaki hangi özelliği ifade eder?

(Çoktan Seçmeli)


Birden fazla sınıfı bir araya getirme yeteneği


İçeriği gizleme ve yalnızca gerekli olanları gösterme


Miras alma yoluyla yeni sınıflar oluşturma


Sınıflar arasında bağımlılık ilişkileri oluşturma


Sınıf içindeki metot ve özelliklerin görünürlüğünü belirleme



Soru 2:
C# dilinde soyutlama için kullanılan anahtar kelime hangisidir?

(Çoktan Seçmeli)


base


virtual


static


abstract


override



Soru 3:
Bir soyut sınıf içinde tanımlanan soyut bir metot ile ilgili verilen bilgilerden hangisi doğrudur?

(Çoktan Seçmeli)


İçerisine metotun yapacağı işlem satırları yazılmadan sadece imzası yazılır.


Bu metot, otomatik olarak kapatılmalıdır.


Soyut metotlar türerilmiş sınıfa kalıtım yoluyla aktarılmaz.


Böyle bir metot, herhangi bir durumda oluşturulmamalıdır.


Soyut metot tanımlandığı sınıf içinde her tür detayı ile birlikte tanımlanır.



Soru 4:
Bir sınıf içinde soyutlama (abstraction) kullanılarak tanımlanan bir özelliğin değeri nerede belirlenmelidir?

(Çoktan Seçmeli)


Sınıfın kendisinde


Sınıfın dışında, ana programda


Sınıfın türetilmiş sınıflarından birinde


Soyutlama kullanılarak özellik tanımlanamaz


Sınıfın kurucu metodu içinde



Soru 5:
C# dilinde soyutlama (abstraction) ve arayüzler (interfaces) arasındaki temel fark nedir?

(Çoktan Seçmeli)


Soyutlama ve arayüzler arasında temel bir fark yoktur, aynı anlamı ifade ederler.


Soyutlama, sınıf içerisindeki metotların görünürlüğünü belirlerken, arayüzlerde metot görünürlüğü belirtilmez.


Arayüzler, sınıfların birden fazla miras almasına izin verirken, soyutlama yalnızca bir tane miras alma sağlar.


Soyutlama, nesne oluşturulmasına izin verirken, arayüzler nesne oluşturmaya izin vermez.


Soyutlama, tamamlanmış metotlar içerebilirken, arayüzler sadece soyut metotlar içerir.



Soru 6:
C#'ta kapsülleme (encapsulation) nedir?

(Çoktan Seçmeli)


Bir sınıfın birden fazla miras alma yeteneği


Sınıf içindeki metot ve özelliklerin görünürlüğünü belirleme


Sınıfın statik olarak tanımlanması


Bir sınıfın içinde başka bir sınıfın kullanılması


Sınıfın instance (örnek) oluşturulmasına izin verilmesi



Soru 7:
Kapsülleme (encapsulation) neyi sağlar?

(Çoktan Seçmeli)


Sınıf içindeki tüm metot ve özelliklerin herkese açık olmasını


Sınıfın başka sınıflardan miras almasını


Sınıfın hiyerarşik olarak düzenlenmesini


Sınıfın statik olmasını


Sınıf içindeki metot ve özelliklerin gizlenmesini ve sadece belirlenen şekilde kullanılmasını



Soru 8:
C#'ta değişkenleri kapsüllemek için hangi erişim belirleyicileri kullanılır?

(Çoktan Seçmeli)


public, protected, private


static, abstract, sealed


virtual, override, new


try, catch, finally


int, string, bool



Soru 9:
Kapsülleme (encapsulation) ile ilgili hangi ifade doğrudur?

(Çoktan Seçmeli)


Kapsülleme, nesne oluşturma işlemidir.


Kapsülleme, sınıf içindeki tüm metot ve özelliklerin herkese açık olmasını sağlar.


Kapsülleme, nesnelerin içeriğini gizleyerek sadece belirli metotlarla erişime izin verir.


Kapsülleme, sınıf içindeki özelliklerin sadece türetilmiş sınıflar tarafından erişilebilmesini sağlar.


Kapsülleme, sınıf içindeki tüm metot ve özelliklerin static olarak tanımlanmasını ifade eder.



Soru 10:
C#'ta kapsülleme (encapsulation) kullanmanın temel amacı nedir?

(Çoktan Seçmeli)


Sınıfların hiyerarşik bir yapıya sahip olmasını sağlamak


Sınıf içeriğini gizleyerek, sadece belirli metotlarla erişimi kontrol etmek


Sınıfların birbirinden miras almasını sağlamak


Sınıfların birden fazla interface'i uygulamasına izin vermek


Sınıf içindeki metot ve özelliklerin herkese açık olmasını sağlamak
