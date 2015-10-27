Okay, here's the lowdown on converting IC. The basic formula is [code]industry = craftsmen + (artisans / 2) + (capitalists * 2) + (clerks * 2)[/code], with capitalists and clerks being adjusted based on literacy.

Then there's the usual gamut of methods of adjusting that value to try and balance things a little, plus some magic spreading industry around if it's more that 10 in a province. Here are some graphs showing the results of the different methods:
[URL='http://s1327.photobucket.com/user/idhrendur/media/Converter%20Stuff/Vanilla%20IC_zpsq4v0ozm4.png.html'][IMG]http://i1327.photobucket.com/albums/u670/idhrendur/Converter%20Stuff/Vanilla%20IC_zpsq4v0ozm4.png[/IMG][/URL]
[URL='http://s1327.photobucket.com/user/idhrendur/media/Converter%20Stuff/LinearIC_zps3kit51v0.png.html'][IMG]http://i1327.photobucket.com/albums/u670/idhrendur/Converter%20Stuff/LinearIC_zps3kit51v0.png[/IMG][/URL]
[URL='http://s1327.photobucket.com/user/idhrendur/media/Converter%20Stuff/Squareroot%20IC_zpssmlffwhx.png.html'][IMG]http://i1327.photobucket.com/albums/u670/idhrendur/Converter%20Stuff/Squareroot%20IC_zpssmlffwhx.png[/IMG][/URL]
[URL='http://s1327.photobucket.com/user/idhrendur/media/Converter%20Stuff/LogarithmicIC_zpskghn209m.png.html'][IMG]http://i1327.photobucket.com/albums/u670/idhrendur/Converter%20Stuff/LogarithmicIC_zpskghn209m.png[/IMG][/URL]
[URL='http://s1327.photobucket.com/user/idhrendur/media/Converter%20Stuff/ICRegional_zps6gkkqvcr.png.html'][IMG]http://i1327.photobucket.com/albums/u670/idhrendur/Converter%20Stuff/ICRegional_zps6gkkqvcr.png[/IMG][/URL]

My cursory opinion is that Linear is probably the best method and should probably be the default one. Also, logarithmic is so terrible that I'm considering dropping it from the code entirely.

Raw data:
Vanilla - [spoiler][code]
africa\10366 - Polokwane,6
africa\10426 - Mafikeng,1
africa\7965 - Durban,1
africa\7978 - Johannesburg,2
africa\8005 - EastLondon,1
africa\8054 - CapeTown,1
africa\9942 - Jima,1
africa\9943 - AdisAbeba,1
asia\6088 - Lingayen,1
asia\6142 - Manila,2
asia\6148 - Bangkok,1
asia\6181 - Legaspi,1
asia\6238 - Iloilo,1
asia\6260 - Bacolod,1
asia\7445 - BadiyatashSham,2
asia\7677 - BanMaeLaLuang,1
asia\7689 - KhonKaen,1
asia\7693 - Phichit,1
asia\7699 - NakhonRatchasima,1
asia\9080 - Stalinabad,5
asia\9131 - Soltanabad,2
asia\9158 - Tehran,1
australia\10438 - Adelaide,3
australia\7923 - Brisbane,2
australia\7950 - Perth,1
australia\7967 - Newcastle,3
australia\7989 - Sydney,6
australia\7990 - Auckland,1
australia\8057 - Melbourne,9
australia\8062 - Geelong,1
australia\8070 - Wellington,2
balkan\4121 - Pleven,4
balkan\4123 - Varna,4
balkan\4181 - Vratsa,1
balkan\4371 - Sofiya,9
balkan\4435 - Plovdiv,3
balkan\4503 - Istanbul,4
balkan\4505 - Duzce,2
balkan\4615 - Bursa,2
balkan\4619 - Ankara,6
balkan\4623 - Sivas,1
balkan\4720 - Salonica,2
balkan\4873 - Larisa,2
balkan\4878 - Afyon,1
balkan\4883 - Gaziantep,2
balkan\4966 - Izmir,1
balkan\5045 - Antalya,1
balkan\5076 - Athina,7
balkan\5077 - Chalkida,1
balkan\5107 - Korinthos,2
balkan\5381 - Irakleio,1
belgium\2196 - Gent,5
belgium\2197 - Antwerpen,5
belgium\2311 - Bruxelles,7
belgium\2312 - Liege,5
belgium\2369 - Namur,2
belgium\2489 - Arlon,1
belgium\8000 - Elisabethville,1
canada\3342 - Ottawa,5
canada\3409 - Kingston,2
canada\3541 - Toronto,2
canada\3603 - GreatBend,2
canada\6671 - Vancouver,1
canada\6682 - Victoria,1
canada\6905 - Quebec,3
canada\6931 - Charlottetown,1
canada\6993 - Sherbrooke,3
canada\6997 - Halifax,1
canada\8256 - Saskatoon,1
canada\8336 - Calgary,1
canada\8364 - Regina,1
canada\8444 - PortagelaPrairie,1
canada\8445 - Winnipeg,1
canada\8619 - SaultSainteMarie,1
canada\8734 - StJohns,1
carribean\7588 - SantaClara,1
carribean\7637 - Guantanamo,1
carribean\7652 - Santiago,1
carribean\9385 - Culiacan,1
carribean\9387 - Monclova,1
carribean\9480 - Galeana,1
carribean\9566 - Leon,1
carribean\9589 - Merida,1
carribean\9604 - CiudaddeMexico,2
carribean\9622 - Colima,2
carribean\9642 - Puebla,3
carribean\9658 - Acapulco,1
carribean\9660 - TuxtlaGutierrez,1
china\4452 - Changchun,6
china\4685 - Shenyang,4
china\4937 - Yingkou,3
china\4979 - Beiping,4
china\5017 - Hohhot,1
china\5018 - Tianjin,2
china\5174 - Taiyuan,6
china\5275 - Jinan,5
china\5383 - Zhengzhou,4
china\5494 - Nanjing,5
china\5515 - Hefei,3
china\5542 - Shanghai,2
china\5681 - Nanchang,4
china\5691 - Jinxi,2
china\5728 - Fuzhou,1
china\5763 - Shaoguan,2
china\5834 - Guangzhou,10
china\5862 - Nanning,3
china\7139 - Harbin,6
china\7417 - Yanan,5
china\7435 - Xian,1
china\7508 - Wuhan,2
china\7514 - Jianli,2
china\7520 - Changsha,3
china\7541 - Guiyang,1
china\7553 - Guilin,5
china\7561 - Kunming,6
china\7586 - Bose,3
china\8909 - MonhHavrhanUul,1
china\9006 - KarlikShan,5
china\9171 - Lanzhou,1
china\9198 - Golmud,5
china\9324 - Minxian,5
china\9415 - Chengde,1
china\9444 - Meishan,6
china\9478 - Chongqing,4
east europe\1178 - Riga,1
east europe\1220 - Jelgava,1
east europe\1306 - Memel,1
east europe\1311 - Daugavpils,1
east europe\1442 - Kaunas,1
east europe\1530 - Alytus,1
east europe\1532 - Wilno,1
east europe\1626 - Danzig,1
east europe\1810 - Bialystok,2
east europe\1813 - Baranavichy,1
east europe\1924 - Poznan,1
east europe\1928 - Warszawa,8
east europe\1933 - Pinsk,1
east europe\2040 - Lodz,3
east europe\2158 - Lublin,2
east europe\2269 - Byczyna,8
east europe\2271 - Czestochowa,1
east europe\2272 - Kielce,4
east europe\2445 - Krakow,3
east europe\2499 - Louny,2
east europe\2509 - Lwow,2
east europe\2562 - Praha,4
east europe\2563 - KutnaHora,2
east europe\2573 - Ternopil,2
east europe\2631 - Ostrava,3
east europe\2693 - Vlasim,1
east europe\2695 - Brno,4
east europe\2769 - IvanoFrankivsk,2
east europe\2769 - Stanislawow,2
east europe\2895 - BanskaBystrica,2
east europe\2897 - Kosice,5
east europe\3027 - Bratislava,8
east europe\3099 - Miskolc,2
east europe\3101 - SatuMare,1
east europe\3162 - Gyor,2
east europe\3164 - Budapest,10
east europe\3172 - Balti,2
east europe\3240 - Chisinau,2
east europe\3300 - Debrecen,4
east europe\3306 - Iasi,3
east europe\3437 - Szeged,1
east europe\3441 - Cluj,2
east europe\3444 - Bacau,1
east europe\3565 - Ljubljana,2
east europe\3569 - Pecs,3
east europe\3573 - Arad,1
east europe\3576 - Sibiu,1
east europe\3577 - Brasov,1
east europe\3633 - Zagreb,3
east europe\3638 - Senta,1
east europe\3645 - Ianca,1
east europe\3706 - Timisoara,1
east europe\3778 - Ploiesti,3
east europe\3840 - NoviSad,2
east europe\3912 - Beograd,9
east europe\3917 - Bucuresti,7
east europe\3919 - Constanta,2
east europe\3987 - Craiova,2
east europe\4174 - Sarajevo,3
east europe\4236 - Split,2
east europe\4368 - Pristina,2
east europe\4429 - Podgorica,1
east europe\4555 - Skopje,1
east europe\906 - Tallinn,1
france\2309 - Lille,5
france\2368 - Hirson,4
france\2425 - Amiens,2
france\2482 - Caen,2
france\2483 - LeHavre,1
france\2484 - Rouen,2
france\2549 - Soissons,2
france\2550 - Reims,2
france\2605 - Quimper,1
france\2613 - Paris,9
france\2618 - Metz,3
france\2739 - Rennes,3
france\2741 - LeMans,2
france\2808 - Orleans,3
france\2815 - Strasbourg,2
france\2870 - Nantes,3
france\3077 - Bourges,2
france\3207 - Niort,3
france\3214 - Dijon,3
france\3347 - Montlucon,1
france\3351 - Besancon,1
france\3479 - Bordeaux,4
france\3484 - Vichy,1
france\3687 - Lyon,6
france\3961 - Toulouse,4
france\4033 - Montpellier,3
france\4229 - Marseille,4
france\4486 - Ajaccio,1
france\5134 - Tunis,1
france\5160 - Alger,1
france\5198 - Constantine,1
france\5299 - Beirut,1
france\5412 - Casablanca,1
france\5458 - Marrakech,1
france\5916 - Hanoi,3
france\6075 - DaNang,2
france\6222 - PhnomPenh,1
france\6236 - Saigon,1
france\9741 - Dakar,1
france\9968 - Abidjan,1
france\9986 - Douala,1
germany\1527 - Konigsberg,6
germany\1570 - Wilhelmshaven,3
germany\1572 - Kiel,3
germany\1736 - Bremen,2
germany\1737 - Hamburg,3
germany\1740 - Rostock,2
germany\1742 - Stettin,4
germany\1798 - Schwerin,2
germany\1857 - Hannover,4
germany\1861 - Berlin,10
germany\1920 - Potsdam,2
germany\1969 - Coesfeld,5
germany\1974 - Magdeburg,3
germany\2085 - Recklinghausen,2
germany\2093 - Cottbus,2
germany\2142 - Dusseldorf,10
germany\2143 - Dortmund,6
germany\2145 - Kassel,2
germany\2148 - Halle,2
germany\2153 - Breslau,6
germany\2207 - Leipzig,3
germany\2208 - Dresden,10
germany\2262 - Erfurt,1
germany\2322 - Altenberg,2
germany\2371 - Bitburg,4
germany\2373 - Koblenz,2
germany\2374 - FrankfurtamMain,7
germany\2376 - Schweinfurt,5
germany\2553 - Saarbrucken,4
germany\2558 - Nurnberg,6
germany\2687 - Stuttgart,10
germany\2884 - Ulm,1
germany\2952 - Munchen,5
germany\2956 - Linz,2
germany\3026 - Wien,10
germany\3090 - Salzburg,1
germany\3227 - Graz,3
germany\3285 - Zurich,4
germany\3289 - Innsbruck,1
germany\3362 - Klagenfurt,1
germany\3422 - Bern,7
germany\3430 - Villach,1
germany\3554 - Geneve,3
holland\1672 - Leeuwarden,1
holland\1673 - Groningen,1
holland\1910 - Amsterdam,8
holland\1966 - Utrecht,1
holland\2081 - Rotterdam,5
holland\2083 - Nijmegen,4
holland\2198 - Eindhoven,3
holland\2429 - Luxembourg,5
holland\50 - Aruba,1
holland\6459 - Palembang,1
holland\6525 - Semarang,2
holland\6531 - Tjilatjap,1
holland\7735 - Medan,1
holland\7793 - Soerabaja,2
italy\3427 - Trento,1
italy\3692 - Milano,10
italy\3696 - Venezia,10
italy\3827 - Torino,7
italy\3900 - Genova,2
italy\3903 - Bologna,7
italy\3971 - Savona,3
italy\4108 - Firenze,3
italy\4301 - Perugia,1
italy\4425 - Pescara,3
italy\4549 - Roma,8
italy\4662 - Foggia,1
italy\4765 - Napoli,4
italy\4914 - Cagliari,1
italy\5203 - RegiodiCalabria,1
italy\5233 - Palermo,2
japan\4522 - Chongjin,1
japan\4691 - Pungsan,1
japan\4896 - Hamhung,1
japan\4986 - Akita,2
japan\5056 - Pyongyang,2
japan\5090 - Chunchon,1
japan\5116 - Soul,4
japan\5120 - Sendai,2
japan\5150 - Niigata,4
japan\5187 - Fukushima,3
japan\5218 - Kanazawa,3
japan\5249 - Taegu,2
japan\5283 - Nagano,2
japan\5310 - Tottori,2
japan\5315 - Tokyo,10
japan\5341 - Pusan,2
japan\5346 - Nagoya,7
japan\5370 - Osaka,10
japan\5388 - Mokpo,2
japan\5425 - Hiroshima,4
japan\5427 - Wakayama,2
japan\5456 - Matsuyama,2
japan\5478 - Susaki,5
japan\5497 - Fakuoka,2
japan\5543 - Nagasaki,4
japan\5641 - Kagoshima,3
japan\5737 - Taipei,2
japan\5809 - Kaohsiung,2
japan\7238 - Sapporo,2
Mongolia\8892 - Ulaanbaatar,5
portugal\10300 - Quelimane,1
portugal\4086 - Porto,3
portugal\4407 - Guarda,1
portugal\4644 - Lisbon,9
portugal\4701 - Elvas,2
portugal\4751 - Evora,1
portugal\4991 - Faro,1
scandinavia\1018 - Kristiansand,1
scandinavia\1059 - Norrkoping,1
scandinavia\1130 - Fredrikshavn,1
scandinavia\1171 - Goteborg,1
scandinavia\1173 - Jonkoping,1
scandinavia\1301 - Arhus,2
scandinavia\1391 - Odense,1
scandinavia\1438 - Malmo,2
scandinavia\1482 - Kobenhavn,9
scandinavia\234 - Oulu,1
scandinavia\291 - Trondheim,1
scandinavia\322 - Umea,1
scandinavia\369 - Vaasa,1
scandinavia\401 - Kuopio,1
scandinavia\463 - Sundsvall,1
scandinavia\537 - Tampere,1
scandinavia\540 - Mikkeli,1
scandinavia\646 - Lillehammer,1
scandinavia\650 - Falun,1
scandinavia\651 - Gavle,1
scandinavia\698 - Viipuri,1
scandinavia\736 - Turku,1
scandinavia\739 - Helsinki,6
scandinavia\808 - Bergen,1
scandinavia\812 - Oslo,7
scandinavia\861 - Sodertalje,1
scandinavia\862 - Stockholm,9
scandinavia\901 - Karlstad,1
scandinavia\939 - Bengtsfors,1
siberia\2864 - Zelenoye,1
siberia\4390 - Vladivostok,1
siberia\6822 - Amur,1
siberia\7105 - Groznyj,1
siberia\8529 - Blinkovo,2
siberia\8594 - Novosibirsk,4
siberia\8595 - Kemerovo,2
siberia\8658 - Barnaul,2
siberia\8746 - Cita,1
siberia\8762 - Karaganda,1
siberia\8903 - Chiili,1
siberia\8999 - Samarkand,1
siberia\9025 - Tashkent,6
south america\10000 - Belem,1
south america\10007 - Guayaquil,1
south america\10035 - Fortaleza,3
south america\10051 - Trujillo,1
south america\10063 - Recife,6
south america\10079 - Lima,7
south america\10082 - SaoRaimmundoNonato,1
south america\10098 - Salvador,3
south america\10106 - Cuzco,1
south america\10150 - Arequipa,1
south america\10151 - LaPaz,6
south america\10159 - Vitoria,5
south america\10174 - Sucre,1
south america\10193 - RiodeJaneiro,6
south america\10204 - Campinas,1
south america\10226 - SaoPaulo,4
south america\10242 - Curitiba,2
south america\10251 - Antofagasta,1
south america\10254 - Asuncion,5
south america\10267 - SanMigueldeTucuman,1
south america\10270 - Eldorado,1
south america\10306 - Cordoba,2
south america\10316 - Rosario,4
south america\10336 - Santiago,9
south america\10372 - ChosMalal,1
south america\10404 - PuertoMont,2
south america\7848 - PortoAlegre,2
south america\7878 - Carmelo,2
south america\7893 - Montevideo,8
south america\7899 - BuenosAires,10
south america\7932 - MardelPlata,5
south america\9740 - Maracaibo,1
south america\9790 - Barranquilla,2
south america\9792 - Caracas,6
south america\9793 - Cumana,1
south america\9869 - Medellin,2
south america\9930 - Bogota,7
south america\9974 - Quito,5
soviet\1037 - Kostroma,1
soviet\1072 - Jaroslavl,1
soviet\1231 - Tver,1
soviet\1235 - Ivanovo,1
soviet\1278 - Vladimir,1
soviet\1291 - Ceboksary,1
soviet\1330 - Kazan,1
soviet\1409 - Moskva,9
soviet\1421 - Saransk,1
soviet\1498 - Kaluga,1
soviet\1499 - Serpuhov,1
soviet\1501 - Rjazan',1
soviet\1534 - Vitsyebsk,1
soviet\1536 - Dorogobuz,2
soviet\1586 - Kirov,1
soviet\1589 - Tula,1
soviet\1601 - Penza,1
soviet\1694 - Minsk,1
soviet\1819 - Brjansk,1
soviet\1941 - Orel,1
soviet\1949 - Tambov,1
soviet\1991 - Homyel,1
soviet\2001 - Lipetsk,1
soviet\2049 - Chernihiv,1
soviet\2068 - Saratov,2
soviet\2170 - Kursk,1
soviet\2222 - Rokytne,3
soviet\2223 - Kyiv,2
soviet\2227 - Sunny,1
soviet\2233 - Voronez,1
soviet\2279 - Zhytomyr,1
soviet\2286 - Belgorod,1
soviet\2401 - Kharkov,2
soviet\2517 - Cherkasy,1
soviet\2519 - Poltava,1
soviet\2575 - Vinnytsya,1
soviet\2843 - Dnipropetrovsk,2
soviet\2857 - Stalingrad,3
soviet\2910 - Synelnykove,1
soviet\2913 - RostovnaDon,2
soviet\2976 - Zaporizhzhya,1
soviet\3046 - Mariupol,1
soviet\311 - Archangelsk,1
soviet\3176 - NovaOdessa,1
soviet\3254 - Tbilisi,1
soviet\3309 - Odessa,2
soviet\3313 - Krasnodar,2
soviet\3380 - Krasnodar,1
soviet\3382 - Majkop,1
soviet\3464 - Astrahan,1
soviet\3581 - Sevastopol,1
soviet\4059 - Batumi,1
soviet\435 - Petrozavodsk,1
soviet\4390 - Vladivostok,1
soviet\6632 - Syktyvkar,1
soviet\6669 - Ufa,2
soviet\6690 - Uljanovsk,1
soviet\6708 - Samara,1
soviet\6727 - Krasnojarskij,1
soviet\7287 - Yerevan,3
soviet\7307 - Baki,2
soviet\7335 - Ashgabat,2
soviet\782 - Leningrad,5
soviet\784 - Tihvin,1
soviet\790 - Vologda,1
soviet\8151 - PROV8151,5
soviet\8191 - Perm,2
soviet\8213 - Tjumen,1
soviet\8366 - Celjabinsk,2
soviet\8393 - Kurgan,1
soviet\8528 - Omsk,1
soviet\8743 - Irkutsk,1
soviet\8928 - Matay,5
soviet\8952 - AlmaAta,5
soviet\9002 - Almaty,6
soviet\909 - Novgorod,1
soviet\968 - Kologriv,3
soviet\989 - Pskov,1
spain\10729 - Tenerife.txt,1
spain\3610 - LaCoruna,3
spain\3746 - Oviedo,2
spain\3884 - Bilbao,2
spain\4218 - Valladolid,4
spain\4353 - Zaragoza,2
spain\4478 - Guadalajara,3
spain\4540 - Madrid,7
spain\4548 - Barcelona,4
spain\4862 - Valencia,3
spain\5030 - Seville,7
spain\5073 - Murcia,1
united kingdom\10130 - DaresSalaam,1
united kingdom\1053 - Rosyth,2
united kingdom\1127 - Glasgow,6
united kingdom\1128 - Edinburgh,2
united kingdom\1255 - Newcastle,7
united kingdom\1341 - Belfast,4
united kingdom\1385 - Armagh,1
united kingdom\1387 - Lancaster,3
united kingdom\1521 - Liverpool,10
united kingdom\1522 - Manchester,2
united kingdom\1563 - Dublin,6
united kingdom\1567 - Sheffield,8
united kingdom\1728 - Birmingham,10
united kingdom\1729 - Leicester,2
united kingdom\1731 - Norwich,5
united kingdom\1787 - Coventry,2
united kingdom\1843 - Cork,4
united kingdom\1850 - Ipswitch,2
united kingdom\1905 - Cardiff,5
united kingdom\1964 - London,10
united kingdom\2018 - Bristol,4
united kingdom\2021 - Dover,4
united kingdom\2078 - Southampton,4
united kingdom\2079 - Brighton,2
united kingdom\2250 - Plymouth,3
united kingdom\5535 - TelAvivYafo,1
united kingdom\5561 - Rashid,1
united kingdom\5586 - ElIskandarya,1
united kingdom\5611 - AlQahira,1
united kingdom\5642 - Bawiti,1
united kingdom\5704 - Asyut,1
united kingdom\5843 - Dhaka,3
united kingdom\5859 - Chittagong,1
united kingdom\5875 - Calcutta,2
united kingdom\5876 - Mungla,1
united kingdom\5889 - Ahmadabad,2
united kingdom\5938 - Cuttack,1
united kingdom\6005 - Bombay,2
united kingdom\6064 - Kolhapur,1
united kingdom\6070 - Rangoon,1
united kingdom\6134 - Madras,1
united kingdom\6255 - Cochin,1
united kingdom\6256 - Madurai,1
united kingdom\6320 - Colombo,2
united kingdom\6334 - AlorSetar,1
united kingdom\6394 - Singapore,1
united kingdom\7532 - Saharsa,2
united kingdom\7570 - Aizawl,1
united kingdom\8048 - Ndola,1
united kingdom\894 - Aberdeen,2
united kingdom\9319 - Srinagar,1
united kingdom\9343 - Multan,1
united kingdom\9345 - Ludhiana,1
united kingdom\9375 - Meerut,2
united kingdom\9467 - Nagaur,2
united kingdom\9469 - Lucknow,4
united kingdom\9618 - Indore,1
united kingdom\9712 - Hyderabad,1
united kingdom\9765 - Khartoum,1
united kingdom\9820 - Kaduna,1
united kingdom\9827 - Bangalore,2
united kingdom\9898 - Kano,1
united kingdom\9977 - PortHarcourt,1
usa\3533 - Sacramento,2
usa\3535 - GrandRapids,3
usa\3658 - SanFransisco,6
usa\3733 - Buffalo,2
usa\3736 - Syracuse,3
usa\3741 - Portland,2
usa\3793 - Milwaukee,6
usa\3797 - Detroit,8
usa\3807 - Manchester,1
usa\3943 - Albany,3
usa\3946 - Worcester,3
usa\4016 - Boston,2
usa\4072 - Cleveland,7
usa\4082 - Hartford,5
usa\4137 - Akron,2
usa\4273 - Pittsburgh,4
usa\4279 - NewYork,10
usa\4333 - Columbus,2
usa\4340 - Harrisburg,4
usa\4342 - Newark,5
usa\4467 - Baltimore,4
usa\4530 - WashingtonDC,6
usa\4532 - Philadelphia,7
usa\4588 - AtlanticCity,1
usa\4643 - Dover,1
usa\4694 - LosAngeles,3
usa\4899 - Richmond,2
usa\4900 - Norfolk,2
usa\5026 - Raleigh,2
usa\5062 - Fayetteville,2
usa\5256 - Sumter,2
usa\5317 - Charleston,2
usa\5795 - Niihau,1
usa\6697 - Seattle,2
usa\6714 - Tacoma,2
usa\6774 - Portland,2
usa\7031 - Montpelier,1
usa\7102 - CedarRapids,3
usa\7104 - Chicago,10
usa\7195 - Peoria,3
usa\7197 - Indianapolis,4
usa\7245 - Cincinnati,2
usa\7281 - StLouis,4
usa\7317 - Charleston,4
usa\7343 - Lynchburg,2
usa\7350 - SanDiego,3
usa\7386 - LittleRock,2
usa\7387 - Memphis,2
usa\7388 - Charlotte,2
usa\7422 - Atlanta,3
usa\7430 - Birmingham,3
usa\7432 - Vidalia,3
usa\7452 - Gulfport,2
usa\7460 - BatonRouge,2
usa\7462 - Mobile,3
usa\7465 - Jacksonville,1
usa\7482 - NewOrleans,2
usa\7483 - Tallahasse,1
usa\7494 - Houston,5
usa\7504 - Orlando,1
usa\7670 - PuertoRico,1
usa\8080 - Miami,1
usa\8645 - Bismarck,1
usa\8706 - Minneapolis,6
usa\8726 - SaltLakeCity,1
usa\8783 - SiouxCity,1
usa\8834 - Omaha,3
usa\8835 - DesMoines,3
usa\8854 - Denver,2
usa\8922 - Topeka,2
usa\8939 - SantaFe,1
usa\8943 - KansasCity,4
usa\8944 - Springfield,3
usa\8962 - Phoenix,1
usa\8966 - Wichita,2
usa\8990 - Tulsa,2
usa\9016 - OklahomaCity,2
usa\9018 - Evansville,4
usa\9019 - Clampton,6
usa\9044 - FortSmith,2
usa\9121 - Dallas,5
usa\9123 - Nashville,2
usa\9153 - Chattanooga,2
usa\9301 - Austin,1
usa\9389 - Tampa,1
usa\9420 - CorpusChristi,3
[/code][/spoiler]
Linear - [spoiler][code]
africa\10350 - WalvisBay,1
africa\8031 - PortElizabeth,1
africa\8054 - CapeTown,1
asia\6237 - Taytay,1
asia\6269 - GingoogCity,4
australia\7817 - Roper,7
australia\7923 - Brisbane,5
australia\7950 - Perth,4
australia\8057 - Melbourne,3
balkan\4251 - Kastamonu,1
balkan\4440 - Akcakoca,1
balkan\4619 - Ankara,1
balkan\4722 - Bandirma,1
balkan\4728 - Kirikkale,1
belgium\2369 - Namur,1
canada\6930 - StLouisdeKent,1
canada\6992 - Montreal,4
canada\8112 - Sitka,2
canada\8364 - Regina,1
canada\8389 - FortChipewyan,1
canada\8445 - Winnipeg,1
canada\8583 - Tuktoyaktuk,1
canada\8654 - Windsor,1
carribean\9145 - Caborca,1
carribean\9504 - Zacatecas,2
carribean\9549 - Aguascalientes,1
china\4456 - Hunchun,8
china\5085 - Renqiu,9
china\5213 - Haiyang,5
china\5401 - Kaifeng,5
china\5435 - Jiawang,6
china\5471 - Chuzhou,5
china\5542 - Shanghai,2
china\5622 - Zhuji,2
china\5635 - Taihu,8
china\5673 - Xiushui,2
china\5736 - Putian,2
china\5835 - Baoan,2
china\5838 - Chaoyang,3
china\7368 - Togtoh,6
china\7435 - Xian,1
china\7503 - Anlu,3
china\7511 - Xianning,1
china\7519 - Yiyang,1
china\7541 - Guiyang,2
china\7573 - Guangnan,3
china\9006 - KarlikShan,2
china\9111 - Hotan,1
china\9415 - Chengde,1
china\9444 - Meishan,1
east europe\1178 - Riga,2
east europe\1626 - Danzig,9
east europe\1685 - Chojnice,2
east europe\1810 - Bialystok,2
east europe\2039 - Sieradz,3
east europe\2221 - Sarny,3
east europe\2439 - NovyBor,8
east europe\2445 - Krakow,1
east europe\2770 - Trembowla,1
east europe\2825 - Mikulov,6
east europe\2959 - Pezinok,8
east europe\3027 - Bratislava,2
east europe\3164 - Budapest,5
east europe\3308 - Rozdilna,1
east europe\3432 - Dravograd,1
east europe\3441 - Cluj,3
east europe\3509 - Aiud,2
east europe\3633 - Zagreb,3
east europe\3911 - Indija,2
east europe\4236 - Split,1
east europe\945 - Risti,1
france\2251 - StOmer,5
france\2483 - LeHavre,10
france\2486 - Noyon,3
france\2552 - Cattenom,10
france\2605 - Quimper,4
france\2741 - LeMans,3
france\2881 - Selestat,4
france\2938 - Thouars,2
france\3014 - Xertigny,6
france\3214 - Dijon,8
france\3273 - LaRochelle,2
france\3345 - Limoges,5
france\3412 - Pauillac,4
france\3550 - ClermontFerrand,5
france\3621 - StClaude,4
france\3757 - Albertville,1
france\3961 - Toulouse,4
france\4033 - Montpellier,2
france\4164 - Marignane,4
france\5160 - Alger,2
france\5955 - NamDinh,1
france\9702 - Kaedi,1
france\9934 - Cayenne,1
germany\1439 - Rauschen,10
germany\1479 - Leck,1
germany\1527 - Konigsberg,2
germany\1571 - Heide,3
germany\1573 - Lauenberg,10
germany\1676 - Bremerhaven,5
germany\1743 - Griefenburg,10
germany\1802 - Kobylanka,7
germany\1857 - Hannover,7
germany\1917 - Braunschweig,10
germany\1974 - Magdeburg,10
germany\2031 - Halberstadt,2
germany\2032 - Bernburg,6
germany\2085 - Recklinghausen,4
germany\2095 - Rawicz,10
germany\2143 - Dortmund,10
germany\2151 - Gorlitz,10
germany\2152 - Hirchberg,10
germany\2209 - Bautzen,4
germany\2210 - Lauban,1
germany\2257 - Koln,10
germany\2268 - Langenbielau,10
germany\2374 - FrankfurtamMain,4
germany\2493 - Mannheim,4
germany\2558 - Nurnberg,4
germany\2817 - Reutlingen,6
germany\2885 - Augsburg,10
germany\2951 - Mindelheim,7
germany\3020 - Weilheim,10
germany\3227 - Graz,4
germany\3285 - Zurich,3
germany\3289 - Innsbruck,3
holland\1674 - Delfzijl,2
holland\2198 - Eindhoven,2
italy\3427 - Trento,1
italy\3630 - Trieste,1
italy\3692 - Milano,4
italy\3696 - Venezia,2
italy\3827 - Torino,6
italy\3903 - Bologna,1
italy\3973 - Pistoia,5
italy\4107 - Pisa,2
italy\4302 - Matelica,2
italy\4424 - Amatrice,10
italy\4765 - Napoli,10
italy\4814 - Laconi,1
italy\4815 - Salerno,2
italy\5233 - Palermo,6
japan\4982 - Wafangdian,6
japan\4983 - Sukchon,3
japan\5020 - Dalian,10
japan\5115 - Kaesong,1
japan\5120 - Sendai,4
japan\5150 - Niigata,4
japan\5341 - Pusan,2
japan\5371 - Nara,4
japan\5425 - Hiroshima,4
japan\5497 - Fakuoka,5
japan\5747 - Hsinchu,1
japan\7214 - Hokkaido,2
Mongolia\8868 - Bulgan,1
Mongolia\9062 - Nomgon,1
portugal\4086 - Porto,3
portugal\4853 - Barrancos,1
scandinavia\1131 - Alingsas,1
scandinavia\1257 - Randers,2
scandinavia\251 - Kongasmaki,3
scandinavia\291 - Trondheim,5
scandinavia\526 - Svelgen,1
scandinavia\733 - Avesta,6
siberia\6700 - Sizran,3
siberia\8186 - Putorana,1
siberia\8457 - Zimovskoye,2
siberia\8496 - SeveroEnisejskij,3
siberia\8627 - LeninskKuzneckij,1
siberia\8824 - Aginskoe,1
south america\10020 - Parnaiba,1
south america\10098 - Salvador,1
south america\10170 - BeloHorizonte,1
south america\10190 - PresidentePrudente,1
south america\10237 - Itaituba,1
south america\10242 - Curitiba,1
south america\7852 - SantaCruzdoSul,1
south america\9849 - Cucuta,1
soviet\1005 - PROV1005,10
soviet\1043 - PROV1043,10
soviet\1117 - PROV1117,10
soviet\115 - Lumbovka,1
soviet\1157 - PROV1157,5
soviet\131 - Kojda,2
soviet\1364 - Klin,3
soviet\1409 - Moskva,10
soviet\1421 - Saransk,5
soviet\1466 - Inza,10
soviet\1499 - Serpuhov,4
soviet\1536 - Dorogobuz,2
soviet\1581 - Zaslawye,1
soviet\1699 - PROV1699,7
soviet\2170 - Kursk,9
soviet\2707 - Haysyn,10
soviet\2772 - Tulchyn,10
soviet\2842 - Oleksandrivka,6
soviet\2903 - Yampil,1
soviet\2913 - RostovnaDon,2
soviet\3047 - Starominskaja,4
soviet\3131 - Kyzylbas,2
soviet\3197 - Zhaltyr,10
soviet\3245 - Novooleksiyivka,2
soviet\3654 - Qax,2
soviet\442 - PROV442,10
soviet\443 - PROV443,10
soviet\481 - PROV481,5
soviet\6663 - NaberezneCelny,6
soviet\6692 - Toljatti,10
soviet\6909 - Munayly,2
soviet\7226 - Izberbas,1
soviet\741 - Morozova,4
soviet\782 - Leningrad,1
soviet\794 - PROV794,4
soviet\8234 - Pervouralsk,2
soviet\8254 - Okhotsk,1
soviet\8743 - Irkutsk,3
soviet\952 - PROV952,2
spain\3610 - LaCoruna,4
spain\3744 - Lugo,5
spain\3886 - Irun,3
spain\4548 - Barcelona,4
spain\4854 - Monesterio,3
spain\4862 - Valencia,4
spain\5030 - Seville,5
spain\5129 - Granada,2
united kingdom\1016 - Stirling,3
united kingdom\10628 - Bermuda,1
united kingdom\10633 - St. Helena,1
united kingdom\1128 - Edinburgh,10
united kingdom\1129 - Dunbar,10
united kingdom\1168 - Selkirk,10
united kingdom\1251 - Larne,9
united kingdom\1255 - Newcastle,10
united kingdom\1299 - Sunderland,6
united kingdom\1383 - Balline,5
united kingdom\1387 - Lancaster,5
united kingdom\1473 - Clifden,10
united kingdom\1474 - Barbados,1
united kingdom\1477 - Preston,10
united kingdom\1521 - Liverpool,10
united kingdom\1666 - Crewe,7
united kingdom\1728 - Birmingham,10
united kingdom\1730 - Peterborough,10
united kingdom\1788 - Northampton,10
united kingdom\1843 - Cork,10
united kingdom\1849 - Cambridge,3
united kingdom\1905 - Cardiff,7
united kingdom\1906 - Gloucester,10
united kingdom\2018 - Bristol,6
united kingdom\5875 - Calcutta,2
united kingdom\5908 - Bhavnagar,2
united kingdom\5986 - Thane,2
united kingdom\5989 - Brahmapur,1
united kingdom\6199 - Mayuram,1
united kingdom\7532 - Saharsa,1
united kingdom\7533 - Darjiling,1
united kingdom\849 - Lossiemouth,10
united kingdom\850 - Peterhead,10
united kingdom\894 - Aberdeen,10
united kingdom\934 - Balmoral,2
united kingdom\9406 - Delhi,1
united kingdom\9435 - Sujangarh,2
united kingdom\9619 - Harda,1
usa\3544 - CrownPoint,9
usa\3597 - Vallejo,10
usa\3658 - SanFransisco,10
usa\3664 - Flint,10
usa\3674 - Rutland,10
usa\3725 - Sunnyvale,10
usa\3729 - Howell,4
usa\3791 - Turlock,8
usa\3793 - Milwaukee,3
usa\3804 - Bennington,10
usa\3943 - Albany,7
usa\4005 - Ashtabula,10
usa\4073 - Warren,10
usa\4079 - Hancock,6
usa\4138 - Youngtown,10
usa\4144 - Garbondale,10
usa\4146 - Bridgeport,6
usa\4211 - Paterson,10
usa\4212 - Stamford,10
usa\4272 - EastLiverpool,10
usa\4279 - NewYork,10
usa\4280 - Brentwood,10
usa\4281 - Southampton,10
usa\4335 - Cambridge,1
usa\4342 - Newark,3
usa\4468 - Reading,10
usa\4531 - NorthEast,10
usa\4532 - Philadelphia,10
usa\4584 - Harrisonburg,5
usa\4801 - Exmore,7
usa\4849 - Palmyra,2
usa\4899 - Richmond,10
usa\5028 - Greenville,10
usa\5065 - Havelock,4
usa\5934 - Hilo,3
usa\6696 - Bremerton,4
usa\6742 - Glenoma,5
usa\7104 - Chicago,8
usa\7197 - Indianapolis,10
usa\7220 - Bloomington,2
usa\7243 - Quincy,1
usa\7281 - StLouis,10
usa\7386 - LittleRock,4
usa\7422 - Atlanta,10
usa\7432 - Vidalia,4
usa\7440 - Jackson,3
usa\7442 - Montgomery,6
usa\7470 - LakeCharles,2
usa\7480 - Gueydan,10
usa\7482 - NewOrleans,4
usa\7483 - Tallahasse,4
usa\8579 - Bozeman,6
usa\8609 - Caldwell,4
usa\8615 - SandHills,3
usa\8679 - StCloud,3
usa\8706 - Minneapolis,4
usa\8777 - Ely,9
usa\8780 - Casper,4
usa\8834 - Omaha,3
usa\8835 - DesMoines,5
usa\8854 - Denver,6
usa\8858 - Maryville,3
usa\8939 - SantaFe,6
usa\8941 - Hays,4
usa\9012 - CasaGrande,4
usa\9045 - Oran,10
usa\9098 - Clarksville,1
usa\9123 - Nashville,4
[/code][/spoiler]
Squareroot - [spoiler][code]
  africa\10350 - WalvisBay,1
  africa\8013 - Rickmond,1
  africa\8031 - PortElizabeth,1
  africa\8054 - CapeTown,1
  asia\6150 - SaKeo,1
  asia\6237 - Taytay,2
  asia\6269 - GingoogCity,6
  asia\7383 - Rasht,1
  asia\7687 - Sukhothai,1
  asia\9106 - Mashhad,1
  asia\9184 - Kermanshah,1
  asia\9189 - Herat,1
  asia\9213 - Baghdad,1
  asia\9282 - Esfahan,1
  asia\9311 - ShahreKord,1
  asia\9461 - BandareLengeh,1
  australia\10489 - MilfordSound,1
  australia\6479 - Madang,1
  australia\6573 - Alotau,1
  australia\7817 - Roper,10
  australia\7923 - Brisbane,10
  australia\7950 - Perth,8
  australia\8057 - Melbourne,4
  balkan\4180 - Montana,1
  balkan\4251 - Kastamonu,2
  balkan\4382 - Tokat,1
  balkan\4440 - Akcakoca,2
  balkan\4497 - Kyustendil,1
  balkan\4619 - Ankara,4
  balkan\4722 - Bandirma,3
  balkan\4728 - Kirikkale,3
  balkan\5171 - Argos,1
  balkan\7269 - Kars,1
  balkan\7285 - Mus,1
  belgium\2369 - Namur,2
  canada\6930 - StLouisdeKent,2
  canada\6992 - Montreal,7
  canada\8082 - Dawson,1
  canada\8112 - Sitka,3
  canada\8258 - BakerLake,1
  canada\8364 - Regina,1
  canada\8389 - FortChipewyan,2
  canada\8445 - Winnipeg,1
  canada\8583 - Tuktoyaktuk,1
  canada\8654 - Windsor,1
  carribean\9145 - Caborca,1
  carribean\9204 - SanPedrodelaGueva,1
  carribean\9419 - Monterrey,1
  carribean\9449 - Mendez,1
  carribean\9504 - Zacatecas,1
  carribean\9549 - Aguascalientes,1
  carribean\9625 - Comalcalco,1
  china\4327 - SuifenHe,4
  china\4456 - Hunchun,10
  china\5085 - Renqiu,8
  china\5213 - Haiyang,5
  china\5401 - Kaifeng,6
  china\5435 - Jiawang,5
  china\5471 - Chuzhou,6
  china\5542 - Shanghai,2
  china\5622 - Zhuji,3
  china\5635 - Taihu,6
  china\5673 - Xiushui,5
  china\5736 - Putian,4
  china\5835 - Baoan,4
  china\5838 - Chaoyang,4
  china\7368 - Togtoh,5
  china\7435 - Xian,2
  china\7503 - Anlu,3
  china\7511 - Xianning,2
  china\7519 - Yiyang,2
  china\7541 - Guiyang,3
  china\7573 - Guangnan,6
  china\8766 - TerektinskijHrebet,1
  china\8872 - Manzhouli,5
  china\9006 - KarlikShan,3
  china\9111 - Hotan,2
  china\9113 - Jiuquan,1
  china\9415 - Chengde,2
  china\9444 - Meishan,1
  east europe\1178 - Riga,4
  east europe\1532 - Wilno,2
  east europe\1626 - Danzig,6
  east europe\1810 - Bialystok,4
  east europe\2039 - Sieradz,4
  east europe\2221 - Sarny,5
  east europe\2439 - NovyBor,7
  east europe\2445 - Krakow,2
  east europe\2770 - Trembowla,2
  east europe\2825 - Mikulov,6
  east europe\2959 - Pezinok,8
  east europe\3027 - Bratislava,4
  east europe\3164 - Budapest,6
  east europe\3308 - Rozdilna,1
  east europe\3432 - Dravograd,1
  east europe\3441 - Cluj,4
  east europe\3509 - Aiud,2
  east europe\3633 - Zagreb,5
  east europe\3911 - Indija,3
  east europe\3919 - Constanta,1
  east europe\4052 - Cuprija,1
  east europe\4236 - Split,1
  east europe\4243 - Nis,2
  east europe\945 - Risti,2
  france\2251 - StOmer,4
  france\2483 - LeHavre,6
  france\2486 - Noyon,4
  france\2552 - Cattenom,5
  france\2605 - Quimper,4
  france\2741 - LeMans,4
  france\2881 - Selestat,3
  france\2938 - Thouars,3
  france\3014 - Xertigny,6
  france\3214 - Dijon,8
  france\3273 - LaRochelle,3
  france\3345 - Limoges,5
  france\3412 - Pauillac,5
  france\3550 - ClermontFerrand,4
  france\3621 - StClaude,5
  france\3757 - Albertville,1
  france\3961 - Toulouse,4
  france\4033 - Montpellier,3
  france\4164 - Marignane,5
  france\5160 - Alger,3
  france\5173 - AlQamishi,1
  france\5955 - NamDinh,2
  france\6129 - PlateauduKontum,1
  france\9702 - Kaedi,1
  france\9934 - Cayenne,1
  germany\1439 - Rauschen,6
  germany\1479 - Leck,1
  germany\1571 - Heide,2
  germany\1573 - Lauenberg,7
  germany\1676 - Bremerhaven,3
  germany\1743 - Griefenburg,9
  germany\1857 - Hannover,5
  germany\1861 - Berlin,3
  germany\1917 - Braunschweig,7
  germany\1974 - Magdeburg,8
  germany\2095 - Rawicz,1
  germany\2143 - Dortmund,7
  germany\2151 - Gorlitz,8
  germany\2152 - Hirchberg,10
  germany\2257 - Koln,5
  germany\2374 - FrankfurtamMain,2
  germany\2493 - Mannheim,3
  germany\2558 - Nurnberg,4
  germany\2817 - Reutlingen,5
  germany\2885 - Augsburg,10
  germany\3020 - Weilheim,3
  germany\3227 - Graz,4
  germany\3285 - Zurich,4
  germany\3289 - Innsbruck,3
  holland\1674 - Delfzijl,3
  holland\2198 - Eindhoven,2
  holland\6430 - Teloekmadjebi,1
  italy\3427 - Trento,1
  italy\3630 - Trieste,2
  italy\3692 - Milano,3
  italy\3696 - Venezia,2
  italy\3827 - Torino,4
  italy\3903 - Bologna,1
  italy\3973 - Pistoia,4
  italy\4107 - Pisa,2
  italy\4424 - Amatrice,9
  italy\4765 - Napoli,8
  italy\4814 - Laconi,1
  italy\5233 - Palermo,4
  italy\5460 - AzZawiyah,1
  italy\5550 - BuayratalHasun,1
  japan\4982 - Wafangdian,10
  japan\4983 - Sukchon,5
  japan\5020 - Dalian,10
  japan\5115 - Kaesong,2
  japan\5120 - Sendai,5
  japan\5150 - Niigata,4
  japan\5341 - Pusan,3
  japan\5371 - Nara,3
  japan\5425 - Hiroshima,5
  japan\5497 - Fakuoka,6
  japan\5747 - Hsinchu,1
  japan\7214 - Hokkaido,2
  Mongolia\8868 - Bulgan,4
  Mongolia\9062 - Nomgon,2
  portugal\4086 - Porto,4
  portugal\4853 - Barrancos,2
  scandinavia\1131 - Alingsas,3
  scandinavia\1257 - Randers,2
  scandinavia\251 - Kongasmaki,10
  scandinavia\291 - Trondheim,10
  scandinavia\337 - Aure,1
  scandinavia\526 - Svelgen,4
  scandinavia\651 - Gavle,4
  scandinavia\733 - Avesta,10
  siberia\6700 - Sizran,8
  siberia\8186 - Putorana,2
  siberia\8328 - Vitim,2
  siberia\8457 - Zimovskoye,6
  siberia\8496 - SeveroEnisejskij,7
  siberia\8627 - LeninskKuzneckij,5
  siberia\8824 - Aginskoe,4
  siberia\8840 - Madeniyet,1
  south america\10020 - Parnaiba,2
  south america\10098 - Salvador,2
  south america\10151 - LaPaz,1
  south america\10170 - BeloHorizonte,2
  south america\10190 - PresidentePrudente,1
  south america\10237 - Itaituba,2
  south america\10242 - Curitiba,1
  south america\7852 - SantaCruzdoSul,3
  south america\9849 - Cucuta,1
  south america\9964 - Florencia,1
  south america\9965 - Santarem,1
  soviet\1005 - PROV1005,10
  soviet\1043 - PROV1043,10
  soviet\1117 - PROV1117,10
  soviet\115 - Lumbovka,6
  soviet\1157 - PROV1157,8
  soviet\131 - Kojda,4
  soviet\1364 - Klin,5
  soviet\1376 - Pocinki,5
  soviet\1409 - Moskva,10
  soviet\1421 - Saransk,10
  soviet\1466 - Inza,10
  soviet\1499 - Serpuhov,8
  soviet\1536 - Dorogobuz,5
  soviet\1581 - Zaslawye,2
  soviet\1699 - PROV1699,9
  soviet\2054 - Glazunovka,2
  soviet\2170 - Kursk,10
  soviet\2707 - Haysyn,10
  soviet\2772 - Tulchyn,10
  soviet\2842 - Oleksandrivka,9
  soviet\2903 - Yampil,3
  soviet\2913 - RostovnaDon,7
  soviet\2995 - Aybas,2
  soviet\3047 - Starominskaja,10
  soviet\3131 - Kyzylbas,10
  soviet\3197 - Zhaltyr,10
  soviet\3245 - Novooleksiyivka,4
  soviet\3582 - Sudak,1
  soviet\3654 - Qax,3
  soviet\442 - PROV442,10
  soviet\443 - PROV443,10
  soviet\481 - PROV481,8
  soviet\6663 - NaberezneCelny,9
  soviet\6692 - Toljatti,10
  soviet\6909 - Munayly,7
  soviet\7226 - Izberbas,2
  soviet\7307 - Baki,1
  soviet\7335 - Ashgabat,1
  soviet\741 - Morozova,9
  soviet\782 - Leningrad,1
  soviet\794 - PROV794,9
  soviet\8109 - Kutopjugan,1
  soviet\8234 - Pervouralsk,6
  soviet\8254 - Okhotsk,2
  soviet\8694 - Susuman,1
  soviet\8743 - Irkutsk,5
  soviet\952 - PROV952,5
  soviet\97 - Kamenka,1
  spain\3610 - LaCoruna,5
  spain\3744 - Lugo,8
  spain\3886 - Irun,6
  spain\4548 - Barcelona,5
  spain\4854 - Monesterio,4
  spain\4862 - Valencia,5
  spain\5030 - Seville,5
  spain\5129 - Granada,4
  spain\9506 - CanaryIslands,1
  united kingdom\10014 - Kuching,1
  united kingdom\10628 - Bermuda,1
  united kingdom\10633 - St. Helena,1
  united kingdom\1128 - Edinburgh,10
  united kingdom\1129 - Dunbar,3
  united kingdom\1251 - Larne,5
  united kingdom\1255 - Newcastle,7
  united kingdom\1473 - Clifden,9
  united kingdom\1474 - Barbados,1
  united kingdom\1521 - Liverpool,9
  united kingdom\1728 - Birmingham,8
  united kingdom\1730 - Peterborough,10
  united kingdom\1843 - Cork,5
  united kingdom\1905 - Cardiff,5
  united kingdom\1906 - Gloucester,7
  united kingdom\5562 - Dumyat,1
  united kingdom\5875 - Calcutta,3
  united kingdom\5892 - Jaleshwar,1
  united kingdom\5908 - Bhavnagar,3
  united kingdom\5986 - Thane,4
  united kingdom\5989 - Brahmapur,2
  united kingdom\6016 - Sandoway,2
  united kingdom\6071 - Thaton,1
  united kingdom\6199 - Mayuram,3
  united kingdom\6303 - Kurunegala,1
  united kingdom\7532 - Saharsa,2
  united kingdom\7533 - Darjiling,2
  united kingdom\7565 - Rewa,1
  united kingdom\7665 - Thayetmyo,1
  united kingdom\849 - Lossiemouth,10
  united kingdom\850 - Peterhead,6
  united kingdom\9406 - Delhi,2
  united kingdom\9435 - Sujangarh,1
  united kingdom\9524 - Shillong,1
  united kingdom\9581 - Jhansi,1
  united kingdom\9619 - Harda,1
  united kingdom\9932 - MaipuriLanding,1
  usa\3597 - Vallejo,10
  usa\3658 - SanFransisco,10
  usa\3664 - Flint,10
  usa\3674 - Rutland,5
  usa\3725 - Sunnyvale,10
  usa\3729 - Howell,1
  usa\3791 - Turlock,2
  usa\3793 - Milwaukee,3
  usa\3804 - Bennington,10
  usa\4005 - Ashtabula,10
  usa\4073 - Warren,10
  usa\4138 - Youngtown,2
  usa\4212 - Stamford,8
  usa\4279 - NewYork,10
  usa\4280 - Brentwood,10
  usa\4342 - Newark,2
  usa\4468 - Reading,5
  usa\4531 - NorthEast,10
  usa\4532 - Philadelphia,10
  usa\4584 - Harrisonburg,4
  usa\4801 - Exmore,4
  usa\4899 - Richmond,9
  usa\5028 - Greenville,9
  usa\5934 - Hilo,2
  usa\6696 - Bremerton,4
  usa\6742 - Glenoma,7
  usa\7104 - Chicago,6
  usa\7197 - Indianapolis,7
  usa\7281 - StLouis,8
  usa\7386 - LittleRock,4
  usa\7422 - Atlanta,10
  usa\7440 - Jackson,3
  usa\7442 - Montgomery,4
  usa\7470 - LakeCharles,2
  usa\7480 - Gueydan,10
  usa\7482 - NewOrleans,4
  usa\7483 - Tallahasse,4
  usa\8579 - Bozeman,6
  usa\8609 - Caldwell,4
  usa\8615 - SandHills,3
  usa\8679 - StCloud,3
  usa\8706 - Minneapolis,3
  usa\8777 - Ely,9
  usa\8780 - Casper,4
  usa\8834 - Omaha,3
  usa\8835 - DesMoines,5
  usa\8854 - Denver,5
  usa\8858 - Maryville,2
  usa\8939 - SantaFe,5
  usa\8941 - Hays,4
  usa\9012 - CasaGrande,4
  usa\9045 - Oran,6
  usa\9123 - Nashville,3
[/code][/spoiler]
Logarithm - [spoiler][code]
carribean\9504 - Zacatecas,2
china\5085 - Renqiu,9
china\5435 - Jiawang,3
china\5635 - Taihu,7
china\7368 - Togtoh,4
east europe\1626 - Danzig,10
east europe\1685 - Chojnice,10
east europe\1746 - Grudziadz,2
east europe\2439 - NovyBor,4
east europe\2959 - Pezinok,6
east europe\3164 - Budapest,1
france\2251 - StOmer,5
france\2483 - LeHavre,10
france\2545 - Falaise,7
france\2552 - Cattenom,10
france\2881 - Selestat,3
france\3014 - Xertigny,1
france\3214 - Dijon,5
france\3621 - StClaude,2
germany\1439 - Rauschen,10
germany\1485 - Labiau,5
germany\1527 - Konigsberg,10
germany\1571 - Heide,4
germany\1573 - Lauenberg,10
germany\1627 - Elbing,4
germany\1676 - Bremerhaven,9
germany\1681 - Wolgast,2
germany\1742 - Stettin,10
germany\1743 - Griefenburg,10
germany\1802 - Kobylanka,10
germany\1857 - Hannover,9
germany\1917 - Braunschweig,10
germany\1972 - Hildesheim,4
germany\1974 - Magdeburg,10
germany\2031 - Halberstadt,10
germany\2032 - Bernburg,10
germany\2085 - Recklinghausen,10
germany\2086 - Hamm,9
germany\2095 - Rawicz,10
germany\2143 - Dortmund,10
germany\2151 - Gorlitz,10
germany\2152 - Hirchberg,10
germany\2205 - Muhlhausen,4
germany\2209 - Bautzen,10
germany\2210 - Lauban,10
germany\2257 - Koln,10
germany\2261 - Gotha,6
germany\2262 - Erfurt,10
germany\2266 - Markllissa,10
germany\2268 - Langenbielau,10
germany\2314 - Duren,10
germany\2323 - Sebnitz,10
germany\2324 - Friedeberg,2
germany\2374 - FrankfurtamMain,8
germany\2430 - Trier,3
germany\2490 - Saarlouis,10
germany\2493 - Mannheim,3
germany\2558 - Nurnberg,4
germany\2817 - Reutlingen,4
germany\2885 - Augsburg,10
germany\2951 - Mindelheim,10
germany\3020 - Weilheim,10
germany\3087 - Marktoberdorf,10
germany\3088 - BadTolz,6
italy\3692 - Milano,5
italy\3696 - Venezia,1
italy\3827 - Torino,8
italy\3903 - Bologna,1
italy\3973 - Pistoia,8
italy\4302 - Matelica,9
italy\4424 - Amatrice,10
italy\4765 - Napoli,10
italy\4815 - Salerno,6
italy\5233 - Palermo,6
japan\5150 - Niigata,1
japan\5371 - Nara,5
soviet\1005 - PROV1005,10
soviet\1043 - PROV1043,10
soviet\1117 - PROV1117,9
soviet\2707 - Haysyn,3
soviet\442 - PROV442,10
soviet\443 - PROV443,4
soviet\6692 - Toljatti,2
united kingdom\1016 - Stirling,10
united kingdom\1052 - Crianlarich,10
united kingdom\1089 - Dunbarton,10
united kingdom\1126 - Campbeltown,4
united kingdom\1128 - Edinburgh,10
united kingdom\1129 - Dunbar,10
united kingdom\1168 - Selkirk,10
united kingdom\1251 - Larne,10
united kingdom\1255 - Newcastle,10
united kingdom\1299 - Sunderland,10
united kingdom\1341 - Belfast,8
united kingdom\1344 - Middlesborough,10
united kingdom\1383 - Balline,10
united kingdom\1387 - Lancaster,10
united kingdom\1389 - Scarborough,5
united kingdom\1428 - Mayo,7
united kingdom\1473 - Clifden,10
united kingdom\1477 - Preston,10
united kingdom\1521 - Liverpool,10
united kingdom\1522 - Manchester,10
united kingdom\1609 - Ennis,3
united kingdom\1666 - Crewe,10
united kingdom\1726 - Aberyswyth,3
united kingdom\1727 - Shewsbury,10
united kingdom\1728 - Birmingham,10
united kingdom\1730 - Peterborough,10
united kingdom\1731 - Norwich,9
united kingdom\1787 - Coventry,8
united kingdom\1788 - Northampton,10
united kingdom\1842 - Killerney,10
united kingdom\1843 - Cork,10
united kingdom\1849 - Cambridge,10
united kingdom\1905 - Cardiff,10
united kingdom\1906 - Gloucester,10
united kingdom\2018 - Bristol,10
united kingdom\2077 - Bournemouth,4
united kingdom\2136 - Weymouth,10
united kingdom\417 - Lerwick,10
united kingdom\452 - Bedford,10
united kingdom\604 - Scapa Flow,10
united kingdom\722 - Stornoway,3
united kingdom\849 - Lossiemouth,10
united kingdom\850 - Peterhead,10
united kingdom\894 - Aberdeen,10
united kingdom\934 - Balmoral,10
united kingdom\9435 - Sujangarh,2
united kingdom\976 - Arbroath,10
usa\3544 - CrownPoint,10
usa\3597 - Vallejo,9
usa\3658 - SanFransisco,10
usa\3664 - Flint,9
usa\3674 - Rutland,10
usa\3793 - Milwaukee,1
usa\3804 - Bennington,10
usa\3874 - Swanton,10
usa\3943 - Albany,10
usa\3944 - NorthAdams,9
usa\4004 - Euclid,5
usa\4005 - Ashtabula,10
usa\4009 - Wellsboro,10
usa\4012 - Kingston,10
usa\4073 - Warren,10
usa\4078 - Towanda,7
usa\4079 - Hancock,10
usa\4080 - Margaretville,10
usa\4081 - Waterbury,2
usa\4082 - Hartford,10
usa\4137 - Akron,10
usa\4138 - Youngtown,10
usa\4143 - NewMillford,10
usa\4144 - Garbondale,10
usa\4145 - Danbury,10
usa\4146 - Bridgeport,10
usa\4147 - NewHaven,2
usa\4203 - Mansfield,10
usa\4204 - Salem,10
usa\4211 - Paterson,10
usa\4212 - Stamford,10
usa\4271 - Canton,10
usa\4272 - EastLiverpool,10
usa\4277 - Hazleton,10
usa\4278 - Stroudsburg,10
usa\4279 - NewYork,10
usa\4280 - Brentwood,10
usa\4281 - Southampton,10
usa\4335 - Cambridge,10
usa\4341 - Pottsville,10
usa\4342 - Newark,5
usa\4468 - Reading,10
usa\4531 - NorthEast,10
usa\4532 - Philadelphia,10
usa\4698 - Salisbury,3
usa\4801 - Exmore,10
usa\4849 - Palmyra,1
usa\4899 - Richmond,10
usa\4990 - NewBern,4
usa\5028 - Greenville,10
usa\5065 - Havelock,10
usa\5934 - Hilo,2
usa\7031 - Montpelier,10
usa\7104 - Chicago,10
usa\7124 - Rockford,1
usa\7197 - Indianapolis,10
usa\7220 - Bloomington,10
usa\7243 - Quincy,5
usa\7281 - StLouis,10
usa\7362 - PolarBluff,5
usa\7422 - Atlanta,10
usa\7431 - Columbus,2
usa\7432 - Vidalia,9
usa\7442 - Montgomery,10
usa\7482 - NewOrleans,2
usa\8615 - SandHills,1
usa\8706 - Minneapolis,1
usa\8941 - Hays,2
usa\8945 - Frankfort,5
usa\9045 - Oran,10
usa\9098 - Clarksville,10
usa\9123 - Nashville,8
[/code][/spoiler]
Regional - [spoiler][code]
,Vanilla,Linear,Squareroot,Logarithm
Africa,14,3,4,0
Asia,21,5,18,0
Australia,28,19,35,0
Balkan,56,5,20,0
Belgium,26,1,2,0
Canada,28,12,20,0
Carribean,17,4,7,2
China,129,81,110,23
East Europe,160,66,83,33
France,95,91,91,43
Germany,172,207,120,366
Holland,36,4,6,0
Italy,64,53,43,64
Japan,89,46,56,6
Mongolia,5,2,6,0
Portugal,18,4,6,0
Scandinavia,58,18,44,0
Siberia,24,11,35,0
South America,127,8,17,0
Soviet,128,199,301,48
Spain,39,30,43,0
United Kingdom,161,220,132,416
USA,251,444,308,580

[/code][/spoiler]


####Previous Discussions
[1](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=13487288&viewfull=1#post13487288) [2](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=13487443&viewfull=1#post13487443) [3](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=13487508&viewfull=1#post13487508) [4](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=13494832&viewfull=1#post13494832) [5](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=13496199&viewfull=1#post13496199) [6](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=13629045&viewfull=1#post13629045) [7](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=13629189&viewfull=1#post13629189) [8](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=13629249&viewfull=1#post13629249) [9](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=15806741&viewfull=1#post15806741) [10](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=18169205&viewfull=1#post18169205) [11](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=18837369&viewfull=1#post18837369) [12](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=18838062&viewfull=1#post18838062) [13](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=18864020&viewfull=1#post18864020) [14](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=18864285&viewfull=1#post18864285) [15](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=18864626&viewfull=1#post18864626) [16](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=18864798&viewfull=1#post18864798) [17](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=18866213&viewfull=1#post18866213) [18](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=18891289&viewfull=1#post18891289) [19](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=18892049&viewfull=1#post18892049) [20](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=18892977&viewfull=1#post18892977) [21](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=18894669&viewfull=1#post18894669) [22](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=18894909&viewfull=1#post18894909) [23](http://forum.paradoxplaza.com/forum/showthread.php?582798-V2-to-HoI3-Converter-Mod!&p=18895446&viewfull=1#post18895446) [24](https://forum.paradoxplaza.com/forum/index.php?threads/v2-to-hoi3-converter-mod.582798/page-36#post-20081899) [25](https://forum.paradoxplaza.com/forum/index.php?threads/v2-to-hoi3-converter-mod.582798/page-36#post-20097645) [26](https://forum.paradoxplaza.com/forum/index.php?threads/v2-to-hoi3-converter-mod.582798/page-36#post-20112592)

##Links
[[Vic2 To Hoi3|Vic2 To Hoi3]]  
[[Home]]