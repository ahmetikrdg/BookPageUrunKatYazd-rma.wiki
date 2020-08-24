* mANUEL OLARAK ürün kategori ilişkilendirmesi yapıcam. Bunun için bookpage.data altındaki seeddatabaseye geldim.Orada 
            new ProductCategory(){products=Product[0],Categories=Categori[0]},//sadece aptallar kitabı Roman 
            new ProductCategory(){products=Product[0],Categories=Categori[2]},//aynı zamanda Bilim kategorisindede olsun
işlemini yaptım çoka çok ilişki kurmak için oluşturduğum yapı. 
//çoka çok ilişki kurmak için oluşturulan yapı.-->context üzerine ekliyorum yukarda.-->Daha sonra webui içindeki bookdb'yi sildim ve update database sorgusu yazdım.-->sonra webui run ettim ki veriler vtye gitsin.
* Şimdi biz mesela 1. kitaba bastık 1 numaralı ürün 1. numaralı ürünü aldığımız zaman kategori bilgisinide almamız gerekiyor.
Peki nasıl alırız? Left join ile. Hem ürünü hemde onun kategorisini alacağız.
bookpage.data --> IProductRepository içine Product GetProductDetails(int id); ekledim. bu prop //kategori için ekledim ürün bilgilerini alacak ve bunun yanında kategori bilgilerini alacak. 
* Daha sonra -->EfCoreProductRepository'e gittim ve arabirim uyguladım.
using(var context=new ShopContext())
            {
                return context.Products
                .Where(i=>i.ProductId==id)//product entitysinin tüm bilgilerini alıyorum bunun yanında productcategoriese geçmek istiyorum onun üzerindende ilgili category bilgisine geçmek istiyorum
                .Include(i=>i.ProductCategories)//producttan productcategoriese gittim 
                .ThenInclude(i=>i.Categories)//ordanda categoriese
                .FirstOrDefault();//kayıt varsa iligli idye uyan product varsa bunu getir ve getirirkende ekstra join işlemleri yapmıi oluyorum.şimdi bunları service katmanındada kullanmam lazım          
            }
-------------------------------------------------------------------------------
* Bookpage.business katmanında IProductService geldim ve Product GetProductDetails(int id); ekledim ve Concrate katmanında ProductManagerde            return _productRepository.GetProductDetails(id); //şimdi burdaki metoduda webui'da kullanıcaz. kullandım.
* webui içinde Models klasörü içinde productdetail.cs oluşturdum ve içine product category ekledim daha sonra bunu BookController'de kullanıcam.
* BookController'de   return View(new ProductDetailModel{//viewmodel içine paketledim
                 product = productt,
                 Category = productt.ProductCategories
                 .Select(i=>i.Categories)// zaten vt'den sorguladığımız bir bilgi üstüne select işlemi yapabiliriz her gelen bilgi üzerinden kategoriye geçeriz
                 .ToList()//ve almış olduğum her kategoriyi foreace kullanıyomuşum gibi i içine kopyaliycam ve gitmiş olduğum productun categorysine gidicem
             });
işlemini yaptım. ve şimdi viewde kullanıcam
* Views Book --> Details.cshtml @model ProductDetailModel olarak değiştirdim ve _ViewImporta Models içindeki roductDetailModel'in usingini ekledimki details.cshtml'de hata vermsin.
Details.cshtml'de foreach oluşturdumki kategori bilgileri dinamik gelsin.

