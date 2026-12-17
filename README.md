# Poland — OpenStreetMap places and cities

The named places and the cities of **Poland** (PL), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 2,596,313 places in 201 part(s) of this repository
- 131,650 cities, towns, villages and hamlets in 11 file(s) under `cities/`
- 268,766 transport stops and 14,483 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **66 cities**, **977 towns** and 130,607 smaller settlements, 131,650 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Biała Podlaska | city | 52.0338 | 23.1194 |
| Białystok | city | 53.1324 | 23.1592 |
| Bielsko-Biała | city | 49.8221 | 19.0449 |
| Bydgoszcz | city | 53.1220 | 18.0003 |
| Bytom | city | 50.3470 | 18.9232 |
| Chełm | city | 51.1339 | 23.4712 |
| Chorzów | city | 50.2979 | 18.9545 |
| Częstochowa | city | 50.8120 | 19.1132 |
| Dąbrowa Górnicza | city | 50.3309 | 19.2079 |
| Elbląg | city | 54.1559 | 19.4045 |
| Gdańsk | city | 54.3483 | 18.6540 |
| Gdynia | city | 54.5165 | 18.5403 |
| Gliwice | city | 50.2941 | 18.6657 |
| Gorzów Wielkopolski | city | 52.7310 | 15.2401 |
| Grudziądz | city | 53.4877 | 18.7558 |
| Jastrzębie-Zdrój | city | 49.9519 | 18.6024 |
| Jaworzno | city | 50.2034 | 19.2722 |
| Jelenia Góra | city | 50.9031 | 15.7344 |
| Kalisz | city | 51.7625 | 18.0895 |
| Katowice | city | 50.2599 | 19.0216 |
| Kielce | city | 50.8720 | 20.6310 |
| Konin | city | 52.2302 | 18.2521 |
| Koszalin | city | 54.1909 | 16.1771 |
| Kraków | city | 50.0620 | 19.9369 |
| Krosno | city | 49.6938 | 21.7651 |
| Legnica | city | 51.2082 | 16.1603 |
| Leszno | city | 51.8436 | 16.5744 |
| Lublin | city | 51.2506 | 22.5701 |
| Mysłowice | city | 50.2415 | 19.1414 |
| Nowy Sącz | city | 49.6249 | 20.6913 |
| Olsztyn | city | 53.7767 | 20.4765 |
| Opole | city | 50.6668 | 17.9236 |
| Ostrołęka | city | 53.0843 | 21.5669 |
| Piekary Śląskie | city | 50.3840 | 18.9456 |
| Piotrków Trybunalski | city | 51.4083 | 19.6962 |
| Poznań | city | 52.4083 | 16.9335 |
| Przemyśl | city | 49.7823 | 22.7750 |
| Płock | city | 52.5465 | 19.7009 |
| Radom | city | 51.4023 | 21.1542 |
| Ruda Śląska | city | 50.2858 | 18.8748 |
| Rybnik | city | 50.0956 | 18.5420 |
| Rzeszów | city | 50.0374 | 22.0047 |
| Siedlce | city | 52.1664 | 22.2765 |
| Siemianowice Śląskie | city | 50.3052 | 19.0276 |
| Skierniewice | city | 51.9569 | 20.1430 |
| Sopot | city | 54.4448 | 18.5685 |
| Sosnowiec | city | 50.2781 | 19.1343 |
| Suwałki | city | 54.0991 | 22.9279 |
| Szczecin | city | 53.4302 | 14.5510 |
| Słupsk | city | 54.4649 | 17.0281 |
| Tarnobrzeg | city | 50.5729 | 21.6792 |
| Tarnów | city | 50.0124 | 20.9881 |
| Toruń | city | 53.0103 | 18.6048 |
| Tychy | city | 50.1144 | 18.9966 |
| Warszawa | city | 52.2320 | 21.0067 |
| Wałbrzych | city | 50.7659 | 16.2825 |
| Wrocław | city | 51.1090 | 17.0327 |
| Włocławek | city | 52.6604 | 19.0720 |
| Zabrze | city | 50.3086 | 18.7864 |
| Zamość | city | 50.7171 | 23.2526 |
| Zielona Góra | city | 51.9384 | 15.5050 |
| Łomża | city | 53.1751 | 22.0728 |
| Łódź | city | 51.7687 | 19.4570 |
| Świnoujście | city | 53.9098 | 14.2511 |
| Świętochłowice | city | 50.2906 | 18.9195 |
| Żory | city | 50.0455 | 18.6944 |
| Aleksandrów Kujawski | town | 52.8765 | 18.6936 |
| Aleksandrów Łódzki | town | 51.8197 | 19.3035 |
| Alwernia | town | 50.0690 | 19.5397 |
| Andrychów | town | 49.8556 | 19.3437 |
| Annopol | town | 50.8852 | 21.8551 |
| Augustów | town | 53.8437 | 22.9802 |
| Babimost | town | 52.1653 | 15.8285 |
| Baborów | town | 50.1564 | 17.9859 |
| Bad Muskau - Mužakow | town | 51.5470 | 14.7215 |
| Baranów Sandomierski | town | 50.4995 | 21.5418 |
| Barcin | town | 52.8632 | 17.9473 |
| Barczewo | town | 53.8297 | 20.6912 |
| Bardo | town | 50.5068 | 16.7403 |
| Barlinek | town | 52.9921 | 15.2166 |
| Bartoszyce | town | 54.2524 | 20.8144 |
| Barwice | town | 53.7446 | 16.3549 |
| Bełchatów | town | 51.3667 | 19.3695 |
| Bełżyce | town | 51.1751 | 22.2750 |
| Biała | town | 50.3854 | 17.6599 |
| Biała Piska | town | 53.6114 | 22.0581 |
| Biała Rawska | town | 51.8076 | 20.4721 |
| Białaczów | town | 51.2985 | 20.2950 |
| Białobrzegi | town | 51.6482 | 20.9498 |
| Białogard | town | 54.0064 | 15.9871 |
| Biały Bór | town | 53.8987 | 16.8377 |
| Biecz | town | 49.7305 | 21.2494 |
| Bielawa | town | 50.6842 | 16.6118 |
| Bielsk Podlaski | town | 52.7688 | 23.1926 |
| Bierutów | town | 51.1253 | 17.5400 |
| Bieruń | town | 50.0932 | 19.0918 |
| Bieżuń | town | 52.9618 | 19.8900 |
| Bircza | town | 49.6912 | 22.4804 |
| Biskupiec | town | 53.8638 | 20.9550 |
| Bisztynek | town | 54.0867 | 20.9088 |
| Biłgoraj | town | 50.5425 | 22.7209 |
| Blachownia | town | 50.7820 | 18.9684 |
| Bobolice | town | 53.9548 | 16.5878 |
| Bobowa | town | 49.7081 | 20.9420 |
| Bobrowniki | town | 52.7792 | 18.9545 |
| Bochnia | town | 49.9694 | 20.4305 |
| Bodzanów | town | 52.5008 | 20.0299 |
| Bodzentyn | town | 50.9408 | 20.9582 |
| Bogatynia | town | 50.9077 | 14.9539 |
| Bogoria | town | 50.6519 | 21.2602 |
| Boguchwała | town | 49.9807 | 21.9392 |
| Boguszów-Gorce | town | 50.7580 | 16.1887 |
| Bojanowo | town | 51.7070 | 16.7488 |
| Bolesławiec | town | 51.1984 | 18.1918 |
| Bolesławiec | town | 51.2630 | 15.5651 |
| Bolimów | town | 52.0762 | 20.1635 |
| Bolków | town | 50.9220 | 16.1005 |
| Borek Wielkopolski | town | 51.9162 | 17.2426 |
| Borne Sulinowo | town | 53.5813 | 16.5381 |
| Branice | town | 50.0506 | 17.7944 |
| Braniewo | town | 54.3826 | 19.8273 |
| Brańsk | town | 52.7454 | 22.8328 |
| Brodnica | town | 53.2581 | 19.3994 |
| Brody | town | 51.7867 | 14.7743 |
| Brok | town | 52.6989 | 21.8602 |
| Brusy | town | 53.8862 | 17.7190 |
| Brwinów | town | 52.1426 | 20.7171 |
| Brzeg | town | 50.8615 | 17.4705 |
| Brzeg Dolny | town | 51.2691 | 16.7081 |
| Brzesko | town | 49.9678 | 20.6069 |
| Brzeszcze | town | 49.9816 | 19.1478 |
| Brzeziny | town | 51.8005 | 19.7518 |
| Brześć Kujawski | town | 52.6048 | 18.9016 |
| Brzostek | town | 49.8785 | 21.4119 |
| Brzozów | town | 49.6950 | 22.0196 |
| Budzyń | town | 52.8914 | 16.9852 |
| Buk | town | 52.3574 | 16.5167 |
| Bukowno | town | 50.2670 | 19.4614 |
| Busko-Zdrój | town | 50.4676 | 20.7192 |
| Bychawa | town | 51.0152 | 22.5345 |
| Byczyna | town | 51.1142 | 18.2143 |
| Bystrzyca Kłodzka | town | 50.2969 | 16.6520 |
| Bytom Odrzański | town | 51.7308 | 15.8269 |
| Bytów | town | 54.1695 | 17.4890 |
| Będzin | town | 50.3231 | 19.1322 |
| Błaszki | town | 51.6525 | 18.4333 |
| Błażowa | town | 49.8856 | 22.1008 |
| Błonie | town | 52.1946 | 20.6170 |
| Cedynia | town | 52.8784 | 14.2031 |
| Cegłów | town | 52.1470 | 21.7382 |
| Chełmek | town | 50.1003 | 19.2543 |
| Chełmno | town | 53.3494 | 18.4235 |
| Chełmża | town | 53.1860 | 18.6113 |
| Chmielnik | town | 50.6146 | 20.7510 |
| Chocianów | town | 51.4168 | 15.8987 |
| Chociwel | town | 53.4664 | 15.3314 |
| Chocz | town | 51.9752 | 17.8707 |
| Chodecz | town | 52.4052 | 19.0273 |
| Chodzież | town | 52.9887 | 16.9159 |
| Chojna | town | 52.9630 | 14.4314 |
| Chojnice | town | 53.6953 | 17.5615 |
| Chojnów | town | 51.2723 | 15.9335 |
| Choroszcz | town | 53.1439 | 22.9885 |
| Chorzele | town | 53.2610 | 20.8979 |
| Choszczno | town | 53.1705 | 15.4167 |
| Chrzanów | town | 50.1412 | 19.4029 |
| Chęciny | town | 50.8001 | 20.4622 |
| Ciechanowiec | town | 52.6788 | 22.4991 |
| Ciechanów | town | 52.8820 | 20.6192 |
| Ciechocinek | town | 52.8826 | 18.7907 |
| Ciepielów | town | 51.2482 | 21.5741 |
| Cieszanów | town | 50.2454 | 23.1301 |
| Cieszyn | town | 49.7489 | 18.6334 |
| Ciężkowice | town | 49.7865 | 20.9737 |
| Cybinka | town | 52.1940 | 14.7969 |
| Czaplinek | town | 53.5607 | 16.2319 |
| Czarna Białostocka | town | 53.2983 | 23.2851 |
| Czarna Woda | town | 53.8442 | 18.0984 |
| Czarne | town | 53.6835 | 16.9422 |
| Czarnków | town | 52.9050 | 16.5640 |
| Czarny Dunajec | town | 49.4405 | 19.8536 |
| Czchów | town | 49.8339 | 20.6731 |
| Czechowice-Dziedzice | town | 49.9112 | 19.0076 |
| Czeladź | town | 50.3185 | 19.0737 |
| Czemierniki | town | 51.6744 | 22.6381 |
| Czempiń | town | 52.1431 | 16.7613 |
| Czerniejewo | town | 52.4296 | 17.4894 |
| Czersk | town | 53.7962 | 17.9756 |
| Czerwieńsk | town | 52.0131 | 15.4212 |
| Czerwionka-Leszczyny | town | 50.1561 | 18.6618 |
| Czerwińsk nad Wisłą | town | 52.3940 | 20.3124 |
| Czyżew | town | 52.7976 | 22.3123 |
| Człopa | town | 53.0885 | 16.1201 |
| Człuchów | town | 53.6651 | 17.3588 |
| Daleszyce | town | 50.8020 | 20.8066 |
| Darłowo | town | 54.4225 | 16.4093 |
| Debrzno | town | 53.5386 | 17.2339 |
| Dobczyce | town | 49.8803 | 20.0905 |
| Dobiegniew | town | 52.9668 | 15.7548 |
| Dobra | town | 51.9162 | 18.6160 |
| Dobra | town | 53.5847 | 15.3073 |
| Dobre | town | 52.3217 | 21.6785 |
| Dobre Miasto | town | 53.9869 | 20.3973 |
| Dobrodzień | town | 50.7289 | 18.4443 |
| Dobrzany | town | 53.3583 | 15.4299 |
| Dobrzyca | town | 51.8668 | 17.6026 |
| Dobrzyń nad Wisłą | town | 52.6375 | 19.3214 |
| Dolsk | town | 51.9866 | 17.0654 |
| Drawno | town | 53.2189 | 15.7580 |
| Drawsko Pomorskie | town | 53.5311 | 15.8134 |
| Drezdenko | town | 52.8396 | 15.8307 |
| Drobin | town | 52.7378 | 19.9893 |
| Drohiczyn | town | 52.3967 | 22.6588 |
| Drzewica | town | 51.4508 | 20.4774 |
| Dubiecko | town | 49.8253 | 22.3916 |
| Dukla | town | 49.5564 | 21.6848 |
| Duszniki-Zdrój | town | 50.4044 | 16.3901 |
| Dynów | town | 49.8135 | 22.2338 |
| Działdowo | town | 53.2347 | 20.1818 |
| Działoszyce | town | 50.3655 | 20.3522 |
| Działoszyn | town | 51.1168 | 18.8652 |
| Dzierzgoń | town | 53.9239 | 19.3480 |
| Dzierżoniów | town | 50.7282 | 16.6515 |
| Dziwnów | town | 54.0278 | 14.7604 |
| Dąbie | town | 52.0872 | 18.8221 |
| Dąbrowa Białostocka | town | 53.6544 | 23.3485 |
| Dąbrowa Tarnowska | town | 50.1743 | 20.9851 |
| Dąbrowice | town | 52.3156 | 19.0845 |
| Dębica | town | 50.0515 | 21.4105 |
| Dęblin | town | 51.5625 | 21.8654 |
| Dębno | town | 52.7397 | 14.7014 |
| Ełk | town | 53.8248 | 22.3616 |
| Frampol | town | 50.6718 | 22.6699 |
| Frankfurt (Oder) | town | 52.3412 | 14.5495 |
| Frombork | town | 54.3584 | 19.6824 |
| Gartz (Oder) | town | 53.2086 | 14.3914 |
| Garwolin | town | 51.8973 | 21.6150 |
| Gielniów | town | 51.3997 | 20.4762 |
| Giżycko | town | 54.0401 | 21.7713 |
| Glinojeck | town | 52.8192 | 20.2863 |
| Gniew | town | 53.8342 | 18.8252 |
| Gniewkowo | town | 52.8944 | 18.4067 |
| Gniezno | town | 52.5360 | 17.5959 |
| Gogolin | town | 50.4926 | 18.0177 |
| Golczewo | town | 53.8241 | 14.9773 |
| Goleniów | town | 53.5657 | 14.8299 |
| Golina | town | 52.2428 | 18.0953 |
| Golub-Dobrzyń | town | 53.1139 | 19.0544 |
| Goniądz | town | 53.4892 | 22.7324 |
| Goraj | town | 50.7212 | 22.6682 |
| Gorlice | town | 49.6583 | 21.1594 |
| Gorzów Śląski | town | 51.0282 | 18.4223 |
| Gostynin | town | 52.4288 | 19.4613 |
| Gostyń | town | 51.8779 | 17.0168 |
| Gowarczów | town | 51.2785 | 20.4381 |
| Gozdnica | town | 51.4373 | 15.0960 |
| Gołańcz | town | 52.9432 | 17.3000 |
| Gołdap | town | 54.3077 | 22.3019 |
| Gościno | town | 54.0516 | 15.6534 |
| Grabów | town | 52.1274 | 19.0085 |
| Grabów nad Prosną | town | 51.5061 | 18.1189 |
| Grajewo | town | 53.6470 | 22.4549 |
| Grodków | town | 50.6982 | 17.3850 |
| Grodzisk Mazowiecki | town | 52.1066 | 20.6313 |
| Grodzisk Wielkopolski | town | 52.2263 | 16.3628 |
| Grybów | town | 49.6251 | 20.9446 |
| Gryfice | town | 53.9149 | 15.1987 |
| Gryfino | town | 53.2536 | 14.4924 |
| Gryfów Śląski | town | 51.0281 | 15.4145 |
| Grójec | town | 51.8655 | 20.8675 |
| Guben | town | 51.9503 | 14.7154 |
| Gubin | town | 51.9509 | 14.7293 |
| Góra | town | 51.6681 | 16.5389 |
| Góra Kalwaria | town | 51.9844 | 21.2140 |
| Górowo Iławeckie | town | 54.2843 | 20.4916 |
| Górzno | town | 53.1981 | 19.6446 |
| Görlitz | town | 51.1563 | 14.9910 |
| Gąbin | town | 52.3994 | 19.7307 |
| Gąsawa | town | 52.7686 | 17.7563 |
| Głogów | town | 51.6634 | 16.0861 |
| Głogów Małopolski | town | 50.1512 | 21.9628 |
| Głogówek | town | 50.3534 | 17.8619 |
| Głowaczów | town | 51.6232 | 21.3177 |
| Głowno | town | 51.9661 | 19.7136 |
| Głubczyce | town | 50.2001 | 17.8302 |
| Głuchołazy | town | 50.3171 | 17.3834 |
| Głuszyca | town | 50.6850 | 16.3730 |
| Hajnówka | town | 52.7384 | 23.5884 |
| Halinów | town | 52.2259 | 21.3529 |
| Hel | town | 54.6066 | 18.8027 |
| Hrubieszów | town | 50.8047 | 23.8874 |
| Imielin | town | 50.1468 | 19.1855 |
| Inowrocław | town | 52.7952 | 18.2596 |
| Inowłódz | town | 51.5237 | 20.2229 |
| Iwaniska | town | 50.7314 | 21.2811 |
| Iwonicz-Zdrój | town | 49.5697 | 21.7932 |
| Izbica | town | 50.8928 | 23.1588 |
| Izbica Kujawska | town | 52.4192 | 18.7644 |
| Iława | town | 53.5976 | 19.5612 |
| Iłowa | town | 51.5007 | 15.1985 |
| Iłża | town | 51.1624 | 21.2373 |
| Ińsko | town | 53.4357 | 15.5483 |
| Jabłonowo Pomorskie | town | 53.3880 | 19.1527 |
| Jadów | town | 52.4783 | 21.6327 |
| Janikowo | town | 52.7532 | 18.1141 |
| Janowiec Wielkopolski | town | 52.7567 | 17.4888 |
| Janów | town | 50.7222 | 19.4362 |
| Janów Lubelski | town | 50.7066 | 22.4111 |
| Janów Podlaski | town | 52.1971 | 23.2079 |
| Jaraczewo | town | 51.9689 | 17.2981 |
| Jarocin | town | 51.9739 | 17.5011 |
| Jarosław | town | 50.0159 | 22.6797 |
| Jasień | town | 51.7515 | 15.0123 |
| Jastarnia | town | 54.7028 | 18.6713 |
| Jastrowie | town | 53.4205 | 16.8150 |
| Jastrząb | town | 51.2468 | 20.9469 |
| Jasło | town | 49.7471 | 21.4743 |
| Jawor | town | 51.0505 | 16.1932 |
| Jawornik Polski | town | 49.8887 | 22.2837 |
| Jaworzyna Śląska | town | 50.9144 | 16.4309 |
| Jedlicze | town | 49.7141 | 21.6422 |
| Jedlina-Zdrój | town | 50.7247 | 16.3480 |
| Jedlnia-Letnisko | town | 51.4303 | 21.3292 |
| Jedwabne | town | 53.2867 | 22.3021 |
| Jelcz-Laskowice | town | 51.0398 | 17.3500 |
| Jeziorany | town | 53.9769 | 20.7459 |
| Jeżów | town | 51.8135 | 19.9688 |
| Jordanów | town | 49.6493 | 19.8300 |
| Jutrosin | town | 51.6536 | 17.1690 |
| Józefów | town | 50.4808 | 23.0541 |
| Józefów | town | 52.1361 | 21.2345 |
| Józefów nad Wisłą | town | 51.0408 | 21.8297 |
| Jędrzejów | town | 50.6394 | 20.3046 |
| Kaczory | town | 53.1021 | 16.8843 |
| Kalety | town | 50.5636 | 18.8858 |
| Kalisz Pomorski | town | 53.2982 | 15.9060 |
| Kalwaria Zebrzydowska | town | 49.8670 | 19.6763 |
| Kamieniec Ząbkowicki | town | 50.5229 | 16.8736 |
| Kamienna Góra | town | 50.7837 | 16.0337 |
| Kamień Krajeński | town | 53.5333 | 17.5199 |
| Kamień Pomorski | town | 53.9654 | 14.7729 |
| Kamieńsk | town | 51.2042 | 19.4971 |
| Kamionka | town | 51.4711 | 22.4644 |
| Karczew | town | 52.0783 | 21.2508 |
| Kargowa | town | 52.0719 | 15.8648 |
| Karlino | town | 54.0410 | 15.8793 |
| Karpacz | town | 50.7747 | 15.7542 |
| Kartuzy | town | 54.3342 | 18.1974 |
| Kazanów | town | 51.2749 | 21.4684 |
| Kazimierz Dolny | town | 51.3220 | 21.9474 |
| Kazimierza Wielka | town | 50.2675 | 20.4853 |
| Kałuszyn | town | 52.2088 | 21.8119 |
| Kańczuga | town | 49.9844 | 22.4132 |
| Kcynia | town | 52.9918 | 17.4874 |
| Kiernozia | town | 52.2688 | 19.8711 |
| Kietrz | town | 50.0796 | 18.0021 |
| Kikół | town | 52.9123 | 19.1203 |
| Kisielice | town | 53.6076 | 19.2594 |
| Kleczew | town | 52.3707 | 18.1780 |
| Kleszczele | town | 52.5742 | 23.3255 |
| Klimontów | town | 50.6564 | 21.4506 |
| Kluczbork | town | 50.9731 | 18.2140 |
| Knurów | town | 50.2216 | 18.6707 |
| Knyszyn | town | 53.3122 | 22.9200 |
| Kobylin | town | 51.7164 | 17.2248 |
| Kobylnica | town | 54.4397 | 16.9968 |
| Kobyłka | town | 52.3387 | 21.1965 |
| Kock | town | 51.6384 | 22.4478 |
| Kolbuszowa | town | 50.2433 | 21.7755 |
| Kolno | town | 53.4109 | 21.9312 |
| Kolonowskie | town | 50.6529 | 18.3831 |
| Koluszki | town | 51.7445 | 19.8180 |
| Koniecpol | town | 50.7725 | 19.6770 |
| Konstancin-Jeziorna | town | 52.0835 | 21.1208 |
| Konstantynów Łódzki | town | 51.7475 | 19.3255 |
| Koprzywnica | town | 50.5932 | 21.5847 |
| Korfantów | town | 50.4880 | 17.5984 |
| Koronowo | town | 53.3140 | 17.9370 |
| Korsze | town | 54.1707 | 21.1442 |
| Kostrzyn | town | 52.3984 | 17.2275 |
| Kostrzyn nad Odrą | town | 52.5899 | 14.6536 |
| Koszyce | town | 50.1670 | 20.5756 |
| Kosów Lacki | town | 52.5961 | 22.1472 |
| Kowal | town | 52.5308 | 19.1499 |
| Kowalewo Pomorskie | town | 53.1543 | 18.8975 |
| Kowary | town | 50.7938 | 15.8338 |
| Koziegłowy | town | 50.5979 | 19.1615 |
| Kozienice | town | 51.5850 | 21.5499 |
| Kołaczyce | town | 49.8077 | 21.4340 |
| Koło | town | 52.2020 | 18.6360 |
| Kołobrzeg | town | 54.1760 | 15.5764 |
| Końskie | town | 51.1910 | 20.4072 |
| Końskowola | town | 51.4091 | 22.0518 |
| Kościan | town | 52.0863 | 16.6450 |
| Kościerzyna | town | 54.1210 | 17.9782 |
| Koźmin Wielkopolski | town | 51.8257 | 17.4529 |
| Koźminek | town | 51.7983 | 18.3384 |
| Kożuchów | town | 51.7455 | 15.5945 |
| Krajenka | town | 53.2971 | 16.9910 |
| Krapkowice | town | 50.4747 | 17.9671 |
| Krasnobród | town | 50.5460 | 23.2116 |
| Krasnystaw | town | 50.9830 | 23.1698 |
| Kraśnik | town | 50.9249 | 22.2292 |
| Krobia | town | 51.7741 | 16.9845 |
| Krosno Odrzańskie | town | 52.0536 | 15.0980 |
| Krotoszyn | town | 51.6959 | 17.4374 |
| Krośniewice | town | 52.2561 | 19.1689 |
| Kruszwica | town | 52.6744 | 18.3255 |
| Krynica Morska | town | 54.3800 | 19.4434 |
| Krynica-Zdrój | town | 49.4206 | 20.9594 |
| Krynki | town | 53.2644 | 23.7726 |
| Krzanowice | town | 50.0179 | 18.1216 |
| Krzepice | town | 50.9707 | 18.7255 |
| Krzeszowice | town | 50.1350 | 19.6320 |
| Krzywiń | town | 51.9629 | 16.8193 |
| Krzyż Wielkopolski | town | 52.8796 | 16.0142 |
| Książ Wielki | town | 50.4429 | 20.1399 |
| Książ Wielkopolski | town | 52.0624 | 17.2396 |
| Kudowa-Zdrój | town | 50.4420 | 16.2416 |
| Kunów | town | 50.9541 | 21.2788 |
| Kurów | town | 51.3889 | 22.1862 |
| Kutno | town | 52.2318 | 19.3570 |
| Kuźnia Raciborska | town | 50.2007 | 18.3106 |
| Kwidzyn | town | 53.7336 | 18.9319 |
| Kórnik | town | 52.2493 | 17.0901 |
| Kąty Wrocławskie | town | 51.0303 | 16.7702 |
| Kędzierzyn-Koźle | town | 50.3449 | 18.2110 |
| Kępice | town | 54.2428 | 16.8897 |
| Kępno | town | 51.2790 | 17.9867 |
| Kętrzyn | town | 54.0764 | 21.3753 |
| Kęty | town | 49.8829 | 19.2239 |
| Kłecko | town | 52.6324 | 17.4283 |
| Kłobuck | town | 50.9025 | 18.9372 |
| Kłodawa | town | 52.2574 | 18.9112 |
| Kłodzko | town | 50.4387 | 16.6552 |
| Latowicz | town | 52.0263 | 21.8075 |
| Lebus | town | 52.4271 | 14.5338 |
| Legionowo | town | 52.3952 | 20.9308 |
| Lesko | town | 49.4689 | 22.3304 |
| Lewin Brzeski | town | 50.7487 | 17.6166 |
| Leśna | town | 51.0242 | 15.2636 |
| Leśnica | town | 50.4286 | 18.1850 |
| Leżajsk | town | 50.2622 | 22.4189 |
| Libiąż | town | 50.1031 | 19.3148 |
| Lidzbark | town | 53.2628 | 19.8232 |
| Lidzbark Warmiński | town | 54.1259 | 20.5806 |
| Limanowa | town | 49.7062 | 20.4217 |
| Lipiany | town | 53.0029 | 14.9709 |
| Lipno | town | 52.8474 | 19.1793 |
| Lipsk | town | 53.7335 | 23.4037 |
| Lipsko | town | 51.1585 | 21.6490 |
| Lubaczów | town | 50.1574 | 23.1226 |
| Lubartów | town | 51.4661 | 22.6053 |
| Lubawa | town | 53.5052 | 19.7494 |
| Lubawka | town | 50.7071 | 16.0004 |
| Lubań | town | 51.1181 | 15.2893 |
| Lubień Kujawski | town | 52.4074 | 19.1602 |
| Lubin | town | 51.3974 | 16.2051 |
| Lubliniec | town | 50.6690 | 18.6826 |
| Lubniewice | town | 52.5120 | 15.2441 |
| Lubomierz | town | 51.0125 | 15.5102 |
| Lubowidz | town | 53.1217 | 19.8408 |
| Luboń | town | 52.3458 | 16.8785 |
| Lubraniec | town | 52.5431 | 18.8316 |
| Lubsko | town | 51.7882 | 14.9721 |
| Lubycza Królewska | town | 50.3412 | 23.5197 |
| Lutomiersk | town | 51.7550 | 19.2121 |
| Lututów | town | 51.3713 | 18.4346 |
| Lwówek | town | 52.4489 | 16.1804 |
| Lwówek Śląski | town | 51.1109 | 15.5850 |
| Lądek-Zdrój | town | 50.3458 | 16.8726 |
| Lębork | town | 54.5391 | 17.7472 |
| Lędziny | town | 50.1379 | 19.1315 |
| Maciejowice | town | 51.6926 | 21.5531 |
| Magnuszew | town | 51.7624 | 21.3828 |
| Maków Mazowiecki | town | 52.8657 | 21.1012 |
| Maków Podhalański | town | 49.7299 | 19.6769 |
| Malbork | town | 54.0358 | 19.0369 |
| Margonin | town | 52.9733 | 17.0949 |
| Marki | town | 52.3255 | 21.1055 |
| Maszewo | town | 53.4962 | 15.0613 |
| Małkinia Górna | town | 52.6932 | 22.0351 |
| Małogoszcz | town | 50.8124 | 20.2648 |
| Małomice | town | 51.5550 | 15.4473 |
| Miasteczko Krajeńskie | town | 53.0977 | 17.0073 |
| Miasteczko Śląskie | town | 50.4916 | 18.9230 |
| Miastko | town | 54.0001 | 16.9775 |
| Michałowo | town | 53.0329 | 23.6067 |
| Miechów | town | 50.3566 | 20.0277 |
| Miejska Górka | town | 51.6552 | 16.9562 |
| Mielec | town | 50.2895 | 21.4230 |
| Mielno | town | 54.2561 | 16.0521 |
| Mieroszów | town | 50.6670 | 16.1862 |
| Mieszkowice | town | 52.7854 | 14.4954 |
| Mieścisko | town | 52.7437 | 17.3295 |
| Mikołajki | town | 53.7982 | 21.5772 |
| Mikołów | town | 50.1692 | 18.9044 |
| Mikstat | town | 51.5315 | 17.9711 |
| Milanówek | town | 52.1262 | 20.6641 |
| Milicz | town | 51.5320 | 17.2752 |
| Mirosławiec | town | 53.3415 | 16.0881 |
| Mirsk | town | 50.9722 | 15.3858 |
| Międzybórz | town | 51.3977 | 17.6650 |
| Międzychód | town | 52.6046 | 15.8935 |
| Międzylesie | town | 50.1480 | 16.6669 |
| Międzyrzec Podlaski | town | 51.9853 | 22.7843 |
| Międzyrzecz | town | 52.4448 | 15.5786 |
| Międzyzdroje | town | 53.9283 | 14.4489 |
| Miękinia | town | 51.1905 | 16.7365 |
| Miłakowo | town | 54.0102 | 20.0711 |
| Miłomłyn | town | 53.7646 | 19.8353 |
| Miłosław | town | 52.2023 | 17.4892 |
| Mińsk Mazowiecki | town | 52.1812 | 21.5587 |
| Modliborzyce | town | 50.7535 | 22.3292 |
| Mogielnica | town | 51.6930 | 20.7234 |
| Mogilno | town | 52.6573 | 17.9501 |
| Morawica | town | 50.7478 | 20.6181 |
| Mordy | town | 52.2113 | 22.5171 |
| Moryń | town | 52.8558 | 14.3968 |
| Morąg | town | 53.9120 | 19.9280 |
| Mosina | town | 52.2456 | 16.8473 |
| Mońki | town | 53.4066 | 22.7984 |
| Mrocza | town | 53.2439 | 17.6069 |
| Mrozy | town | 52.1656 | 21.8002 |
| Mrągowo | town | 53.8661 | 21.3046 |
| Mszana Dolna | town | 49.6780 | 20.0820 |
| Mszczonów | town | 51.9740 | 20.5128 |
| Murowana Goślina | town | 52.5759 | 17.0098 |
| Muszyna | town | 49.3562 | 20.8968 |
| Myszków | town | 50.5737 | 19.3219 |
| Myszyniec | town | 53.3832 | 21.3421 |
| Myślenice | town | 49.8346 | 19.9384 |
| Myślibórz | town | 52.9248 | 14.8665 |
| Mława | town | 53.1116 | 20.3832 |
| Młynary | town | 54.1876 | 19.7229 |
| Nakło nad Notecią | town | 53.1387 | 17.5999 |
| Namysłów | town | 51.0766 | 17.7186 |
| Narol | town | 50.3488 | 23.3274 |
| Nasielsk | town | 52.5868 | 20.8130 |
| Nałęczów | town | 51.2876 | 22.2148 |
| Nekla | town | 52.3656 | 17.4145 |
| Nidzica | town | 53.3614 | 20.4276 |
| Niemcza | town | 50.7163 | 16.8350 |
| Niemodlin | town | 50.6416 | 17.6211 |
| Niepołomice | town | 50.0331 | 20.2172 |
| Nieszawa | town | 52.8334 | 18.9011 |
| Nisko | town | 50.5199 | 22.1399 |
| Nowa Dęba | town | 50.4135 | 21.7541 |
| Nowa Ruda | town | 50.5792 | 16.5015 |
| Nowa Sarzyna | town | 50.3198 | 22.3435 |
| Nowa Sól | town | 51.8020 | 15.7176 |
| Nowa Słupia | town | 50.8640 | 21.0907 |
| Nowe | town | 53.6462 | 18.7291 |
| Nowe Brzesko | town | 50.1323 | 20.3767 |
| Nowe Miasteczko | town | 51.6908 | 15.7312 |
| Nowe Miasto | town | 52.6563 | 20.6307 |
| Nowe Miasto Lubawskie | town | 53.4256 | 19.5936 |
| Nowe Miasto nad Pilicą | town | 51.6167 | 20.5796 |
| Nowe Skalmierzyce | town | 51.7109 | 17.9943 |
| Nowe Warpno | town | 53.7253 | 14.2811 |
| Nowogard | town | 53.6688 | 15.1226 |
| Nowogrodziec | town | 51.1971 | 15.3987 |
| Nowogród | town | 53.2281 | 21.8798 |
| Nowogród Bobrzański | town | 51.7987 | 15.2365 |
| Nowy Dwór Gdański | town | 54.2146 | 19.1151 |
| Nowy Dwór Mazowiecki | town | 52.4306 | 20.7155 |
| Nowy Korczyn | town | 50.2994 | 20.8091 |
| Nowy Staw | town | 54.1343 | 19.0087 |
| Nowy Targ | town | 49.4818 | 20.0305 |
| Nowy Tomyśl | town | 52.3178 | 16.1292 |
| Nowy Wiśnicz | town | 49.9153 | 20.4622 |
| Nysa | town | 50.4738 | 17.3325 |
| Oborniki | town | 52.6455 | 16.8100 |
| Oborniki Śląskie | town | 51.3011 | 16.9145 |
| Obrzycko | town | 52.7064 | 16.5252 |
| Odolanów | town | 51.5742 | 17.6735 |
| Odrzywół | town | 51.5193 | 20.5558 |
| Ogrodzieniec | town | 50.4522 | 19.5214 |
| Okonek | town | 53.5348 | 16.8516 |
| Olecko | town | 54.0398 | 22.4934 |
| Olesno | town | 50.8767 | 18.4219 |
| Oleszyce | town | 50.1682 | 23.0315 |
| Oleśnica | town | 50.4507 | 21.0637 |
| Oleśnica | town | 51.2095 | 17.3805 |
| Olkusz | town | 50.2788 | 19.5596 |
| Olsztyn | town | 50.7495 | 19.2687 |
| Olsztynek | town | 53.5834 | 20.2816 |
| Olszyna | town | 51.0656 | 15.3753 |
| Opalenica | town | 52.3088 | 16.4124 |
| Opatowiec | town | 50.2426 | 20.7238 |
| Opatów | town | 50.8018 | 21.4238 |
| Opatówek | town | 51.7394 | 18.2137 |
| Opoczno | town | 51.3782 | 20.2932 |
| Opole Lubelskie | town | 51.1475 | 21.9664 |
| Orneta | town | 54.1155 | 20.1303 |
| Orzesze | town | 50.1439 | 18.7756 |
| Orzysz | town | 53.8098 | 21.9474 |
| Osieck | town | 51.9662 | 21.4187 |
| Osieczna | town | 51.9034 | 16.6762 |
| Osiek | town | 50.5194 | 21.4426 |
| Osjaków | town | 51.2890 | 18.7911 |
| Ostritz | town | 51.0149 | 14.9328 |
| Ostroróg | town | 52.6267 | 16.4492 |
| Ostrowiec Świętokrzyski | town | 50.9399 | 21.3874 |
| Ostrzeszów | town | 51.4258 | 17.9332 |
| Ostróda | town | 53.7028 | 19.9623 |
| Ostrów Lubelski | town | 51.4968 | 22.8560 |
| Ostrów Mazowiecka | town | 52.8000 | 21.8976 |
| Ostrów Wielkopolski | town | 51.6495 | 17.8167 |
| Otmuchów | town | 50.4654 | 17.1730 |
| Otwock | town | 52.1041 | 21.2681 |
| Otyń | town | 51.8473 | 15.7104 |
| Ozimek | town | 50.6789 | 18.2125 |
| Ozorków | town | 51.9636 | 19.2918 |
| Oława | town | 50.9432 | 17.2957 |
| Ośno Lubuskie | town | 52.4551 | 14.8682 |
| Oświęcim | town | 50.0382 | 19.2214 |
| Ożarów | town | 50.8864 | 21.6656 |
| Ożarów Mazowiecki | town | 52.2081 | 20.7942 |
| Pabianice | town | 51.6640 | 19.3535 |
| Pacanów | town | 50.4000 | 21.0410 |
| Paczków | town | 50.4643 | 17.0064 |
| Pajęczno | town | 51.1469 | 18.9957 |
| Pakość | town | 52.8073 | 18.0900 |
| Parczew | town | 51.6390 | 22.9000 |
| Parzęczew | town | 51.9489 | 19.2072 |
| Pasym | town | 53.6522 | 20.7917 |
| Pasłęk | town | 54.0626 | 19.6565 |
| Pelplin | town | 53.9283 | 18.6978 |
| Pełczyce | town | 53.0422 | 15.3059 |
| Piaseczno | town | 52.0747 | 21.0271 |
| Piaski | town | 51.1378 | 22.8475 |
| Piastów | town | 52.1813 | 20.8416 |
| Piechowice | town | 50.8495 | 15.5976 |
| Piekoszów | town | 50.8814 | 20.4642 |
| Pieniężno | town | 54.2386 | 20.1258 |
| Pierzchnica | town | 50.6974 | 20.7544 |
| Pieszyce | town | 50.7124 | 16.5816 |
| Pieńsk | town | 51.2458 | 15.0450 |
| Pilawa | town | 51.9596 | 21.5271 |
| Pilica | town | 50.4681 | 19.6574 |
| Pilzno | town | 49.9786 | 21.2908 |
| Pionki | town | 51.4730 | 21.4438 |
| Piotrków Kujawski | town | 52.5506 | 18.4987 |
| Pisz | town | 53.6291 | 21.8083 |
| Piszczac | town | 51.9805 | 23.3776 |
| Piwniczna-Zdrój | town | 49.4406 | 20.7142 |
| Piątek | town | 52.0690 | 19.4800 |
| Piła | town | 53.1511 | 16.7380 |
| Piława Górna | town | 50.6826 | 16.7435 |
| Pińczów | town | 50.5202 | 20.5256 |
| Pleszew | town | 51.8961 | 17.7866 |
| Pniewy | town | 52.5090 | 16.2566 |
| Pobiedziska | town | 52.4773 | 17.2870 |
| Poddębice | town | 51.8927 | 18.9519 |
| Podkowa Leśna | town | 52.1218 | 20.7295 |
| Pogorzela | town | 51.8224 | 17.2310 |
| Polanica-Zdrój | town | 50.4079 | 16.5107 |
| Polanów | town | 54.1192 | 16.6872 |
| Police | town | 53.5486 | 14.5657 |
| Polkowice | town | 51.5039 | 16.0713 |
| Poniatowa | town | 51.1930 | 22.0650 |
| Poniec | town | 51.7650 | 16.8060 |
| Poręba | town | 50.4876 | 19.3379 |
| Połaniec | town | 50.4329 | 21.2811 |
| Połczyn-Zdrój | town | 53.7649 | 16.0953 |
| Prabuty | town | 53.7560 | 19.2044 |
| Praszka | town | 51.0554 | 18.4485 |
| Prochowice | town | 51.2734 | 16.3644 |
| Proszowice | town | 50.1927 | 20.2918 |
| Pruchnik | town | 49.9061 | 22.5161 |
| Prudnik | town | 50.3217 | 17.5801 |
| Prusice | town | 51.3714 | 16.9601 |
| Pruszcz | town | 53.3294 | 18.1994 |
| Pruszcz Gdański | town | 54.2608 | 18.6462 |
| Pruszków | town | 52.1626 | 20.8080 |
| Przasnysz | town | 53.0190 | 20.8804 |
| Przecław | town | 50.1939 | 21.4799 |
| Przedbórz | town | 51.0868 | 19.8744 |
| Przedecz | town | 52.3342 | 18.8985 |
| Przemków | town | 51.5275 | 15.7874 |
| Przeworsk | town | 50.0602 | 22.4924 |
| Przyrów | town | 50.8051 | 19.5254 |
| Przysucha | town | 51.3585 | 20.6286 |
| Przytyk | town | 51.4669 | 20.9056 |
| Prószków | town | 50.5787 | 17.8700 |
| Pszczyna | town | 49.9778 | 18.9424 |
| Pszów | town | 50.0396 | 18.3949 |
| Puck | town | 54.7204 | 18.4113 |
| Puszczykowo | town | 52.2884 | 16.8596 |
| Puławy | town | 51.4172 | 21.9721 |
| Pułtusk | town | 52.7051 | 21.0840 |
| Pyrzyce | town | 53.1461 | 14.8925 |
| Pyskowice | town | 50.3981 | 18.6277 |
| Pyzdry | town | 52.1694 | 17.6871 |
| Płoty | town | 53.8043 | 15.2680 |
| Płońsk | town | 52.6227 | 20.3705 |
| Rabka-Zdrój | town | 49.6077 | 19.9623 |
| Racibórz | town | 50.0917 | 18.2197 |
| Raciąż | town | 52.7811 | 20.1181 |
| Radków | town | 50.5042 | 16.4014 |
| Radlin | town | 50.0487 | 18.4792 |
| Radomsko | town | 51.0675 | 19.4446 |
| Radomyśl Wielki | town | 50.1964 | 21.2762 |
| Radoszyce | town | 51.0737 | 20.2598 |
| Radymno | town | 49.9517 | 22.8183 |
| Radziejów | town | 52.6251 | 18.5269 |
| Radzionków | town | 50.4003 | 18.9026 |
| Radzymin | town | 52.4176 | 21.1808 |
| Radzyń Chełmiński | town | 53.3850 | 18.9352 |
| Radzyń Podlaski | town | 51.7827 | 22.6209 |
| Radłów | town | 50.0831 | 20.8477 |
| Rajgród | town | 53.7299 | 22.6903 |
| Rakoniewice | town | 52.1394 | 16.2738 |
| Raszków | town | 51.7182 | 17.7277 |
| Rawa Mazowiecka | town | 51.7625 | 20.2519 |
| Rawicz | town | 51.6102 | 16.8584 |
| Recz | town | 53.2602 | 15.5468 |
| Reda | town | 54.6043 | 18.3505 |
| Rejowiec | town | 51.0945 | 23.2833 |
| Rejowiec Fabryczny | town | 51.1192 | 23.2467 |
| Resko | town | 53.7734 | 15.4056 |
| Reszel | town | 54.0483 | 21.1422 |
| Rogoźno | town | 52.7523 | 16.9936 |
| Ropczyce | town | 50.0529 | 21.6116 |
| Rozprza | town | 51.3017 | 19.6447 |
| Ruciane-Nida | town | 53.6504 | 21.5598 |
| Rudnik nad Sanem | town | 50.4448 | 22.2440 |
| Rumia | town | 54.5701 | 18.3927 |
| Rychtal | town | 51.1448 | 17.8485 |
| Rychwał | town | 52.0706 | 18.1668 |
| Rydułtowy | town | 50.0584 | 18.4172 |
| Rydzyna | town | 51.7864 | 16.6673 |
| Ryglice | town | 49.8783 | 21.1380 |
| Ryki | town | 51.6267 | 21.9357 |
| Rymanów | town | 49.5761 | 21.8676 |
| Ryn | town | 53.9387 | 21.5441 |
| Rypin | town | 53.0673 | 19.4060 |
| Rzepin | town | 52.3443 | 14.8383 |
| Rzgów | town | 51.6628 | 19.4909 |
| Różan | town | 52.8893 | 21.3993 |
| Sandomierz | town | 50.6793 | 21.7495 |
| Sanniki | town | 52.3309 | 19.8669 |
| Sanok | town | 49.5609 | 22.2070 |
| Sejny | town | 54.1057 | 23.3497 |
| Serock | town | 52.5135 | 21.0731 |
| Sianów | town | 54.2282 | 16.2943 |
| Siechnice | town | 51.0324 | 17.1507 |
| Siedliszcze | town | 51.1946 | 23.1649 |
| Siemiatycze | town | 52.4279 | 22.8627 |
| Sieniawa | town | 50.1781 | 22.6102 |
| Siennica | town | 52.0915 | 21.6194 |
| Sienno | town | 51.0850 | 21.4734 |
| Sieradz | town | 51.5943 | 18.7379 |
| Sieraków | town | 52.6514 | 16.0808 |
| Sierpc | town | 52.8529 | 19.6675 |
| Siewierz | town | 50.4710 | 19.2319 |
| Skalbmierz | town | 50.3171 | 20.3997 |
| Skarszewy | town | 54.0718 | 18.4460 |
| Skaryszew | town | 51.3106 | 21.2524 |
| Skarżysko-Kamienna | town | 51.1139 | 20.8579 |
| Skawina | town | 49.9748 | 19.8266 |
| Skała | town | 50.2304 | 19.8535 |
| Skoczów | town | 49.7999 | 18.7878 |
| Skoki | town | 52.6726 | 17.1531 |
| Skwierzyna | town | 52.5968 | 15.5011 |
| Skórcz | town | 53.7946 | 18.5243 |
| Skępe | town | 52.8672 | 19.3465 |
| Sobków | town | 50.6987 | 20.4544 |
| Sobótka | town | 50.8993 | 16.7445 |
| Sochaczew | town | 52.2297 | 20.2379 |
| Sochocin | town | 52.6899 | 20.4708 |
| Sokołów Małopolski | town | 50.2312 | 22.1189 |
| Sokołów Podlaski | town | 52.4082 | 22.2526 |
| Sokółka | town | 53.4049 | 23.4996 |
| Solec Kujawski | town | 53.0792 | 18.2246 |
| Solec nad Wisłą | town | 51.1350 | 21.7655 |
| Sompolno | town | 52.3884 | 18.5030 |
| Sośnicowice | town | 50.2723 | 18.5299 |
| Spišská Stará Ves | town | 49.3832 | 20.3598 |
| Stalowa Wola | town | 50.5653 | 22.0644 |
| Stanisławów | town | 52.2898 | 21.5472 |
| Starachowice | town | 51.0519 | 21.0761 |
| Stargard | town | 53.3380 | 15.0351 |
| Starogard Gdański | town | 53.9672 | 18.5321 |
| Staroźreby | town | 52.6322 | 19.9876 |
| Stary Sącz | town | 49.5640 | 20.6366 |
| Staszów | town | 50.5612 | 21.1678 |
| Stawiski | town | 53.3798 | 22.1549 |
| Stawiszyn | town | 51.9182 | 18.1115 |
| Stepnica | town | 53.6514 | 14.6299 |
| Stoczek Łukowski | town | 51.9614 | 21.9713 |
| Stopnica | town | 50.4383 | 20.9386 |
| Stronie Śląskie | town | 50.2916 | 16.8737 |
| Strumień | town | 49.9172 | 18.7635 |
| Stryków | town | 51.9009 | 19.6037 |
| Strzegom | town | 50.9601 | 16.3462 |
| Strzelce Krajeńskie | town | 52.8786 | 15.5327 |
| Strzelce Opolskie | town | 50.5109 | 18.3005 |
| Strzeleczki | town | 50.4595 | 17.8548 |
| Strzelin | town | 50.7809 | 17.0684 |
| Strzelno | town | 52.6302 | 18.1734 |
| Strzyżów | town | 49.8702 | 21.7856 |
| Stąporków | town | 51.1380 | 20.5573 |
| Stęszew | town | 52.2794 | 16.6999 |
| Sucha Beskidzka | town | 49.7408 | 19.5906 |
| Suchań | town | 53.2799 | 15.3188 |
| Suchedniów | town | 51.0472 | 20.8387 |
| Suchowola | town | 53.5786 | 23.1058 |
| Sulechów | town | 52.0855 | 15.6259 |
| Sulejów | town | 51.3549 | 19.8891 |
| Sulejówek | town | 52.2434 | 21.2777 |
| Sulmierzyce | town | 51.6064 | 17.5278 |
| Sulęcin | town | 52.4414 | 15.1161 |
| Supraśl | town | 53.2100 | 23.3361 |
| Suraż | town | 52.9492 | 22.9564 |
| Susz | town | 53.7167 | 19.3385 |
| Sułkowice | town | 49.8408 | 19.8012 |
| Swarzędz | town | 52.4104 | 17.0771 |
| Syców | town | 51.3079 | 17.7198 |
| Szadek | town | 51.6917 | 18.9770 |
| Szamocin | town | 53.0290 | 17.1217 |
| Szamotuły | town | 52.6120 | 16.5831 |
| Szczawnica | town | 49.4266 | 20.4761 |
| Szczawno-Zdrój | town | 50.8008 | 16.2516 |
| Szczebrzeszyn | town | 50.6947 | 22.9787 |
| Szczecinek | town | 53.7080 | 16.6944 |
| Szczekociny | town | 50.6260 | 19.8195 |
| Szczucin | town | 50.3090 | 21.0752 |
| Szczuczyn | town | 53.5630 | 22.2856 |
| Szczyrk | town | 49.7166 | 19.0255 |
| Szczytna | town | 50.4169 | 16.4408 |
| Szczytno | town | 53.5655 | 20.9916 |
| Szepietowo | town | 52.8713 | 22.5474 |
| Szklarska Poręba | town | 50.8268 | 15.5221 |
| Szlichtyngowa | town | 51.7141 | 16.2446 |
| Szprotawa | town | 51.5651 | 15.5368 |
| Sztum | town | 53.9199 | 19.0305 |
| Szubin | town | 53.0117 | 17.7439 |
| Szydłowiec | town | 51.2239 | 20.8575 |
| Szydłów | town | 50.5908 | 21.0046 |
| Sędziszów | town | 50.5648 | 20.0538 |
| Sędziszów Małopolski | town | 50.0716 | 21.7007 |
| Sępopol | town | 54.2679 | 21.0144 |
| Sępólno Krajeńskie | town | 53.4547 | 17.5348 |
| Sława | town | 51.8807 | 16.0703 |
| Sławków | town | 50.2985 | 19.3898 |
| Sławno | town | 54.3630 | 16.6789 |
| Słomniki | town | 50.2404 | 20.0811 |
| Słubice | town | 52.3558 | 14.5662 |
| Słupca | town | 52.2873 | 17.8714 |
| Tarczyn | town | 51.9803 | 20.8340 |
| Tarnogród | town | 50.3613 | 22.7419 |
| Tarnowskie Góry | town | 50.4445 | 18.8555 |
| Tczew | town | 54.0866 | 18.7936 |
| Terespol | town | 52.0756 | 23.6134 |
| Tolkmicko | town | 54.3202 | 19.5270 |
| Tomaszów Lubelski | town | 50.4469 | 23.4166 |
| Tomaszów Mazowiecki | town | 51.5317 | 20.0084 |
| Torzym | town | 52.3139 | 15.0828 |
| Toszek | town | 50.4551 | 18.5181 |
| Trzcianka | town | 53.0418 | 16.4615 |
| Trzciel | town | 52.3652 | 15.8732 |
| Trzcińsko-Zdrój | town | 52.9660 | 14.6076 |
| Trzebiatów | town | 54.0626 | 15.2657 |
| Trzebinia | town | 50.1598 | 19.4709 |
| Trzebnica | town | 51.3096 | 17.0626 |
| Trzemeszno | town | 52.5601 | 17.8209 |
| Tuchola | town | 53.5881 | 17.8590 |
| Tuchów | town | 49.8952 | 21.0538 |
| Tuczno | town | 53.1944 | 16.1548 |
| Tuliszków | town | 52.0771 | 18.2949 |
| Turek | town | 52.0159 | 18.5019 |
| Turobin | town | 50.8218 | 22.7449 |
| Tuszyn | town | 51.6031 | 19.5445 |
| Tułowice | town | 50.5954 | 17.6533 |
| Twardogóra | town | 51.3646 | 17.4696 |
| Tychowo | town | 53.9287 | 16.2567 |
| Tyczyn | town | 49.9638 | 22.0337 |
| Tykocin | town | 53.2077 | 22.7730 |
| Tyszowce | town | 50.6172 | 23.6982 |
| Tłuszcz | town | 52.4302 | 21.4355 |
| Ujazd | town | 50.3892 | 18.3504 |
| Ujazd | town | 51.5980 | 19.9218 |
| Ujście | town | 53.0532 | 16.7324 |
| Ulanów | town | 50.4904 | 22.2626 |
| Uniejów | town | 51.9741 | 18.7933 |
| Urzędów | town | 50.9939 | 22.1436 |
| Ustka | town | 54.5811 | 16.8613 |
| Ustroń | town | 49.7182 | 18.8028 |
| Ustrzyki Dolne | town | 49.4302 | 22.5877 |
| Vidnava | town | 50.3724 | 17.1861 |
| Wadowice | town | 49.8835 | 19.4925 |
| Warka | town | 51.7851 | 21.1834 |
| Warta | town | 51.7082 | 18.6251 |
| Wasilków | town | 53.1987 | 23.2057 |
| Wałcz | town | 53.2698 | 16.4671 |
| Wejherowo | town | 54.6026 | 18.2479 |
| Wielbark | town | 53.3984 | 20.9463 |
| Wieleń | town | 52.8943 | 16.1713 |
| Wielichowo | town | 52.1183 | 16.3521 |
| Wieliczka | town | 49.9824 | 20.0602 |
| Wieluń | town | 51.2204 | 18.5701 |
| Wieruszów | town | 51.2952 | 18.1511 |
| Wilamowice | town | 49.9167 | 19.1525 |
| Wiskitki | town | 52.0869 | 20.3833 |
| Wisła | town | 49.6524 | 18.8709 |
| Witkowo | town | 52.4396 | 17.7725 |
| Witnica | town | 52.6729 | 14.8972 |
| Wiązów | town | 50.8139 | 17.2017 |
| Więcbork | town | 53.3526 | 17.4874 |
| Wiślica | town | 50.3485 | 20.6745 |
| Wleń | town | 51.0169 | 15.6745 |
| Wodzisław | town | 50.5211 | 20.1909 |
| Wodzisław Śląski | town | 50.0024 | 18.4630 |
| Wojcieszów | town | 50.9517 | 15.9217 |
| Wojkowice | town | 50.3653 | 19.0366 |
| Wojnicz | town | 49.9573 | 20.8364 |
| Wolbrom | town | 50.3848 | 19.7599 |
| Wolbórz | town | 51.5036 | 19.8303 |
| Wolin | town | 53.8438 | 14.6157 |
| Wolsztyn | town | 52.1172 | 16.1127 |
| Wołczyn | town | 51.0190 | 18.0496 |
| Wołomin | town | 52.3469 | 21.2420 |
| Wołów | town | 51.3364 | 16.6487 |
| Woźniki | town | 50.5871 | 19.0595 |
| Wronki | town | 52.7100 | 16.3743 |
| Września | town | 52.3251 | 17.5652 |
| Wschowa | town | 51.8038 | 16.3173 |
| Wyrzysk | town | 53.1570 | 17.2627 |
| Wysoka | town | 53.1829 | 17.0797 |
| Wysokie Mazowieckie | town | 52.9155 | 22.5131 |
| Wyszków | town | 52.5928 | 21.4585 |
| Wyszogród | town | 52.3884 | 20.1913 |
| Wyśmierzyce | town | 51.6251 | 20.8119 |
| Wąbrzeźno | town | 53.2800 | 18.9473 |
| Wąchock | town | 51.0738 | 21.0117 |
| Wągrowiec | town | 52.8072 | 17.1973 |
| Wąsosz | town | 51.5641 | 16.6931 |
| Wąwolnica | town | 51.2935 | 22.1465 |
| Węgliniec | town | 51.2871 | 15.2241 |
| Węgorzewo | town | 54.2138 | 21.7417 |
| Węgorzyno | town | 53.5412 | 15.5602 |
| Węgrów | town | 52.3989 | 22.0175 |
| Władysławowo | town | 54.7937 | 18.4056 |
| Włodawa | town | 51.5466 | 23.5532 |
| Włodowice | town | 50.5521 | 19.4504 |
| Włodowice | town | 50.5521 | 19.4504 |
| Włoszczowa | town | 50.8521 | 19.9668 |
| Zabłudów | town | 53.0148 | 23.3379 |
| Zagórz | town | 49.5099 | 22.2633 |
| Zagórów | town | 52.1690 | 17.9002 |
| Zakliczyn | town | 49.8564 | 20.8087 |
| Zaklików | town | 50.7554 | 22.1020 |
| Zakopane | town | 49.2969 | 19.9505 |
| Zakroczym | town | 52.4333 | 20.6117 |
| Zalewo | town | 53.8459 | 19.6061 |
| Zambrów | town | 52.9855 | 22.2412 |
| Zaniemyśl | town | 52.1552 | 17.1618 |
| Zator | town | 49.9963 | 19.4377 |
| Zawadzkie | town | 50.6066 | 18.4801 |
| Zawichost | town | 50.8074 | 21.8524 |
| Zawidów | town | 51.0258 | 15.0610 |
| Zawiercie | town | 50.4844 | 19.4334 |
| Zbąszynek | town | 52.2436 | 15.8139 |
| Zbąszyń | town | 52.2501 | 15.9209 |
| Zduny | town | 51.6463 | 17.3776 |
| Zduńska Wola | town | 51.6029 | 18.9333 |
| Zdzieszowice | town | 50.4203 | 18.1193 |
| Zelów | town | 51.4650 | 19.2196 |
| Zgierz | town | 51.8561 | 19.4052 |
| Zgorzelec | town | 51.1477 | 15.0079 |
| Zielonka | town | 52.3109 | 21.1523 |
| Ziębice | town | 50.6008 | 17.0406 |
| Zlaté Hory | town | 50.2638 | 17.3954 |
| Zwierzyniec | town | 50.6146 | 22.9706 |
| Zwoleń | town | 51.3565 | 21.5845 |
| Ząbki | town | 52.2935 | 21.1157 |
| Ząbkowice Śląskie | town | 50.5893 | 16.8112 |
| Złocieniec | town | 53.5311 | 16.0107 |
| Złoczew | town | 51.4181 | 18.6060 |
| Złotoryja | town | 51.1248 | 15.9170 |
| Złoty Stok | town | 50.4429 | 16.8747 |
| Złotów | town | 53.3632 | 17.0347 |
| Ćmielów | town | 50.8918 | 21.5101 |
| Český Těšín | town | 49.7464 | 18.6261 |
| Łabiszyn | town | 52.9529 | 17.9206 |
| Łagów | town | 50.7755 | 21.0840 |
| Łapy | town | 52.9908 | 22.8830 |
| Łasin | town | 53.5196 | 19.0870 |
| Łask | town | 51.5930 | 19.1335 |
| Łaskarzew | town | 51.7890 | 21.5922 |
| Łaszczów | town | 50.5326 | 23.7264 |
| Łaziska Górne | town | 50.1501 | 18.8391 |
| Łazy | town | 50.4276 | 19.3949 |
| Łańcut | town | 50.0691 | 22.2321 |
| Łeba | town | 54.7585 | 17.5554 |
| Łobez | town | 53.6391 | 15.6213 |
| Łobżenica | town | 53.2603 | 17.2548 |
| Łochów | town | 52.5304 | 21.6853 |
| Łomianki | town | 52.3355 | 20.8950 |
| Łopuszno | town | 50.9486 | 20.2506 |
| Łosice | town | 52.2115 | 22.7173 |
| Łowicz | town | 52.1077 | 19.9448 |
| Łuków | town | 51.9301 | 22.3791 |
| Łęczna | town | 51.3003 | 22.8868 |
| Łęczyca | town | 52.0594 | 19.2016 |
| Łęknica | town | 51.5382 | 14.7445 |
| Ścinawa | town | 51.4165 | 16.4260 |
| Ślesin | town | 52.3708 | 18.3059 |
| Śmigiel | town | 52.0127 | 16.5271 |
| Śrem | town | 52.0909 | 17.0170 |
| Środa Wielkopolska | town | 52.2284 | 17.2778 |
| Środa Śląska | town | 51.1639 | 16.5942 |
| Świdnica | town | 50.8425 | 16.4870 |
| Świdnik | town | 51.2205 | 22.6999 |
| Świdwin | town | 53.7746 | 15.7768 |
| Świebodzice | town | 50.8596 | 16.3196 |
| Świebodzin | town | 52.2498 | 15.5325 |
| Świecie | town | 53.4072 | 18.4455 |
| Świeradów-Zdrój | town | 50.9093 | 15.3332 |
| Świerzawa | town | 51.0151 | 15.8921 |
| Świątniki Górne | town | 49.9346 | 19.9525 |
| Żabno | town | 50.1335 | 20.8859 |
| Żagań | town | 51.6148 | 15.3204 |
| Żarki | town | 50.6260 | 19.3646 |
| Żarnów | town | 51.2480 | 20.1720 |
| Żary | town | 51.6385 | 15.1423 |
| Żarów | town | 50.9438 | 16.4923 |
| Żelechów | town | 51.8097 | 21.8955 |
| Żerków | town | 52.0687 | 17.5634 |
| Żmigród | town | 51.4717 | 16.9083 |
| Żnin | town | 52.8469 | 17.7239 |
| Żukowo | town | 54.3458 | 18.3648 |
| Żuromin | town | 53.0672 | 19.9078 |
| Żychlin | town | 52.2440 | 19.6261 |
| Żyrardów | town | 52.0543 | 20.4435 |
| Żywiec | town | 49.6890 | 19.2031 |
| Багратионовск | town | 54.3868 | 20.6405 |
| Крылово | town | 54.3318 | 21.5525 |
| Нижанковичі | town | 49.6759 | 22.8080 |
| Нижанковичі | town | 49.6791 | 22.8077 |
| Устилуг | town | 50.8622 | 24.1505 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
