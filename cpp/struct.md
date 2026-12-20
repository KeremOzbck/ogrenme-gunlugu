# C++ struct Yapısı

## Nerede karşılaştım?
C++ dersinde birbiriyle ilişkili farklı veri tiplerini tek bir çatı altında toplamak için verilen `struct` örneklerini incelerken karşılaştım.

## Ne öğrendim?
`struct` ile kendi veri tipimizi tanımlayabiliyoruz. Yapıyı tanımlamak bellekte hemen değişken oluşturmaz; sonrasında bu yapı tipinde değişken tanımlayıp küme parantezi `{}` ile başlangıç değeri verebilir ve üyelerine nokta (`.`) operatörüyle erişebiliriz.

## Örnek
```
#include <iostream>
#include <string>
using namespace std;

struct Kitap {
    string ad;
    int sayfaSayisi;
};

int main() {
    Kitap k1 = {"Algoritmalar", 320};
    cout << k1.ad << " - " << k1.sayfaSayisi << " sayfa" << endl;
    return 0;
}
```

## Kaynak
[C++ Ders Deposu - 19 struct](https://github.com/sinanilyas/cpp/tree/master/Windows/19%20struct)
