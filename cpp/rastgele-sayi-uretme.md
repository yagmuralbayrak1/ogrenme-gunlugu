# C++'ta Rastgele Sayi Uretme

## Nerede karşılaştım?
Programlama dersinde simülasyon, test veya oyun senaryoları için farklı değerler üretmem gerektiğinde bu konuyla karşılaştım.

## Ne öğrendim?
Rastgele sayı üretirken başlangıç tohumu ayarlamayı ve üretilen değerleri belirli bir aralığa sınırlandırmayı öğrendim.

## Örnek
```cpp
#include <cstdlib>
#include <ctime>
#include <iostream>

int main() {
    std::srand(static_cast<unsigned int>(std::time(nullptr)));
    int sayi = (std::rand() % 100) + 1; // 1 ile 100 arasi
    std::cout << sayi << "\n";
    return 0;
}
```

## Kaynak
[sinanilyas/cpp - 21 rastgele sayi uretme](https://github.com/sinanilyas/cpp/tree/master/Windows/21%20rastgele%20sayi%20uretme)
