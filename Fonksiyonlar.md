## Üst Alma İşlemi
Üst alma işlemi v0.31 sürümü ve öncesinde sadece artılı(+) değerler yani mutlak değerler ile işlem yapabiliyordu.
Yeni sürüm(v0.32) ile 10 sayısını eksili(-) değerler ile işlem yapabilir hale getirildi.

Normal bir sayının üstünü alma:

10 üssü 2:
`ust("10","2");`

25 üssü 3:
`ust("25","3");`

10 üssü -2:
`ust("10","-5");`

## Yüzdelik Hesaplama
Yüzdelik hesaplama işlemi v0.33 ile birlikte gelen yeni bir özellik.Fonksiyon dışarı bir değer döndürür ve bu değeri echo ile ekrana yazabilirsiniz.

24 sayısında 2 sayısının yüzdelik değer:
`echo $hm->yuzde_al(24,2);`