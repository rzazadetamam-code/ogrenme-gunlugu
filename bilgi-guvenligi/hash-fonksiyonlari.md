
# Hash Fonksiyonları ve Veri Bütünlüğü

## Nerede karşılaştım?

Bilgisayar Mühendisliğine Giriş dersi kapsamında bilgi güvenliği ve dijital verilerin korunması konularını araştırırken hash fonksiyonlarıyla karşılaştım. Bir dosyanın veya mesajın değiştirilip değiştirilmediğinin nasıl kontrol edilebildiğini öğrenmek istedim.

## Ne öğrendim?

Hash fonksiyonları, verileri belirli uzunlukta bir özet değere dönüştürmek için kullanılır. Bu değere hash değeri veya özet değer adı verilir. Aynı veri, aynı hash algoritmasıyla işlendiğinde her zaman aynı sonucu üretir.

SHA-256, 256 bit uzunluğunda bir özet değer üreten kriptografik hash algoritmasıdır. Bu değer onaltılık sayı sisteminde 64 karakterle gösterilir. Girdi üzerinde yapılan küçük bir değişiklik bile hash değerinin büyük ölçüde değişmesine neden olabilir.

Kriptografik hash fonksiyonları şifrelemeden farklıdır. Hash değerinden orijinal veriye ulaşmak pratikte mümkün olmayacak şekilde tasarlanırlar.

Veri bütünlüğü kontrolünde bir dosyanın hesaplanan hash değeri, güvenilir bir kaynaktan alınan orijinal hash değeriyle karşılaştırılır. Değerler farklıysa verinin değiştiği anlaşılır. Hash fonksiyonları dosya doğrulama, dijital imzalar ve sürüm kontrol sistemleri gibi birçok alanda kullanılmaktadır.

## Örnek

Python programlama dilinin hashlib kütüphanesi kullanılarak birbirinden yalnızca bir karakter farklı olan iki metnin SHA-256 değerleri hesaplanabilir.

```
import hashlib

veri1 = "abc"
veri2 = "abd"

hash1 = hashlib.sha256(veri1.encode("utf-8")).hexdigest()
hash2 = hashlib.sha256(veri2.encode("utf-8")).hexdigest()

print("Birinci hash:", hash1)
print("Ikinci hash:", hash2)
print("Hash degerleri ayni mi?", hash1 == hash2)
```

Programın çıktısı:

```
Birinci hash:
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad

Ikinci hash:
a52d159f262b2c6ddb724a61840befc36eb30c88877a4030b65cbe86298449c9

Hash degerleri ayni mi? False
```

Bu örnekte yalnızca bir karakter değiştirilmesine rağmen iki farklı hash değeri elde edilmiştir. Böylece veride meydana gelen küçük bir değişikliğin bile hash değerleri karşılaştırılarak tespit edilebildiği görülmektedir.

## Kaynak

[NIST - Secure Hash Standard (FIPS 180-4)](https://csrc.nist.gov/pubs/fips/180-4/upd1/final)

[Python Resmi Dokümantasyonu - hashlib](https://docs.python.org/3/library/hashlib.html)
