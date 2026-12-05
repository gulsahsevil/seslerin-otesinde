<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Seslerin Ötesinde | Türk İşaret Dili ve Erişilebilir İletişim</title>
<meta name="description" content="Her işaret bir anlam, her iletişim bir köprü.">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:wght@600;800&family=Nunito:wght@400;600;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#fbf8f3;--card:#fff;--ink:#221d3d;--soft:#5d5878;--line:#e9e3f3;--mor:#6d4bd0;--lav:#b9a4f5;--tur:#0f9f9a;--mer:#ff6f61;--tur2:#ffb067;--btn:#fff;--sh:0 10px 30px rgba(74,50,150,.12)}
html[data-theme=dark]{--bg:#0e1230;--card:#181e47;--ink:#f2efff;--soft:#bfbadf;--line:#303769;--mor:#b9a4f5;--tur:#4fd6cf;--mer:#ff8d82;--btn:#14112b;--sh:0 10px 30px rgba(0,0,0,.35)}
html.hc{--bg:#000;--card:#000;--ink:#fff;--soft:#fff;--line:#fff;--mor:#ffe600;--tur:#00ffff;--mer:#ffb3ab;--lav:#ffe600;--btn:#000;--sh:none}
html.hc .grad,html.hc .hero,html.hc .cat{background:#000!important;color:#fff!important;border:2px solid #fff;-webkit-text-fill-color:#fff}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Nunito,system-ui,Segoe UI,sans-serif;background:var(--bg);color:var(--ink);line-height:1.65;overflow-x:hidden}
html.readable body{font-family:Verdana,Arial,sans-serif;letter-spacing:.03em;word-spacing:.08em}
html.calm *{animation:none!important;transition:none!important}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
h1,h2,h3{font-family:Fraunces,Georgia,serif;line-height:1.2}
h2{font-size:clamp(1.6rem,4vw,2.3rem);margin:2.2rem 0 .6rem}
h3{font-size:1.15rem;margin-bottom:.35rem}
p{margin:.35rem 0}.soft{color:var(--soft)}
a{color:var(--mor)}
:focus-visible{outline:3px solid var(--mer);outline-offset:3px}
.skip{position:absolute;left:-999px}.skip:focus{left:8px;top:8px;background:var(--card);padding:.5rem 1rem;z-index:99}
header{position:sticky;top:0;z-index:20;background:var(--card);border-bottom:1px solid var(--line)}
.bar{max-width:1180px;margin:auto;padding:.6rem 16px;display:flex;align-items:center;gap:.6rem;flex-wrap:wrap}
.logo{display:flex;align-items:center;gap:.55rem;text-decoration:none;color:var(--ink);font:800 1.15rem Fraunces,Georgia,serif;margin-right:auto}
nav{display:flex;flex-wrap:wrap;gap:.2rem;width:100%}
nav a{padding:.35rem .75rem;border-radius:99px;text-decoration:none;color:var(--ink);font-weight:600;font-size:.92rem}
nav a:hover{background:var(--line)}
nav a[aria-current=page]{background:var(--mor);color:var(--btn)}
#menuBtn{display:none}
@media(max-width:860px){#menuBtn{display:inline-flex}nav{display:none;flex-direction:column}nav.open{display:flex}}
button,.btn{font:800 .95rem Nunito,system-ui,sans-serif;border:2px solid var(--mor);background:var(--mor);color:var(--btn);padding:.55rem 1.1rem;border-radius:99px;cursor:pointer;text-decoration:none;display:inline-flex;align-items:center;gap:.35rem;justify-content:center;transition:transform .2s,box-shadow .2s}
button:hover,.btn:hover{transform:translateY(-2px);box-shadow:var(--sh)}
.ghost{background:transparent;color:var(--mor)}
button:disabled{opacity:.5;cursor:default;transform:none}
main{max-width:1180px;margin:auto;padding:16px 16px 60px;min-height:70vh;animation:in .45s}
@keyframes in{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:none}}
.hero{position:relative;overflow:hidden;border-radius:34px;padding:clamp(1.5rem,5vw,4rem);color:#fff;background:linear-gradient(120deg,#4b2aa8,#7b52d9,#0b8f93,#d9536a);background-size:300% 300%;animation:flow 14s ease infinite;display:grid;grid-template-columns:1.4fr 1fr;gap:1.5rem;align-items:center}
@keyframes flow{50%{background-position:100% 50%}}
.hero h1{font-size:clamp(2.2rem,7vw,4.4rem)}
.hero .btn{background:#fff;color:#35207d;border-color:#fff}
.hero .btn.alt{background:transparent;color:#fff}
.hero svg{width:100%;max-width:360px;justify-self:center}
@media(max-width:760px){.hero{grid-template-columns:1fr}}
.quote{font:600 1.25rem Fraunces,Georgia,serif;font-style:italic;min-height:3.4em;margin:1rem 0}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(min(250px,100%),1fr));gap:1rem;margin-top:1rem}
.card{background:var(--card);border:1px solid var(--line);border-radius:22px;padding:1.2rem;box-shadow:var(--sh);transition:transform .25s}
.card.lift:hover{transform:translateY(-6px) rotate(-.4deg)}
.cat{display:block;color:#fff;text-decoration:none;border-radius:22px;padding:1.2rem;box-shadow:var(--sh);transition:transform .25s;border:0;text-align:left}
.cat:hover{transform:translateY(-6px)}
.c0{background:linear-gradient(135deg,#6d4bd0,#8d63d8)}.c1{background:linear-gradient(135deg,#087f83,#14788f)}.c2{background:linear-gradient(135deg,#c93f55,#d4564a)}.c3{background:linear-gradient(135deg,#b45309,#a8481c)}
.big{font-size:2.4rem;display:block}
.float{display:inline-block;animation:bob 3.5s ease-in-out infinite}
@keyframes bob{50%{transform:translateY(-8px)}}
.chips{display:flex;flex-wrap:wrap;gap:.4rem;margin:.8rem 0}
.chips button{padding:.35rem .8rem;font-size:.85rem}
input,select{font:inherit;padding:.7rem 1rem;border-radius:14px;border:2px solid var(--line);background:var(--card);color:var(--ink);width:100%}
.row{display:flex;gap:.5rem;flex-wrap:wrap;align-items:center}
.media{aspect-ratio:16/10;border-radius:16px;border:2px dashed var(--lav);display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;overflow:hidden;margin:.6rem 0;padding:.4rem;font-size:.85rem}
.media iframe,.media video,.media img{width:100%;height:100%;border:0;object-fit:contain}
.tag{display:inline-block;font-size:.75rem;font-weight:800;padding:.15rem .6rem;border-radius:99px;border:2px solid var(--mer);color:var(--ink)}
.tag.ok{border-color:var(--tur)}
.opt{display:flex;width:100%;text-align:left;justify-content:flex-start;margin:.45rem 0;border-radius:16px;background:transparent;color:var(--ink);border-color:var(--lav)}
.opt.good{border-color:var(--tur);background:rgba(20,184,166,.2)}.opt.bad{border-color:var(--mer);background:rgba(255,111,97,.2)}
.opt:disabled{opacity:.95}
.scene{width:100%;max-height:260px;border-radius:18px;background:linear-gradient(rgba(185,164,245,.35),rgba(255,176,103,.25))}
.person{animation:bob 4s ease-in-out infinite}.p2{animation-delay:-2s}
.pop{animation:pop .5s}@keyframes pop{from{opacity:0;transform:scale(.6)}}
.bubble{transform-origin:center;transform-box:fill-box}
.tiles{display:grid;grid-template-columns:repeat(auto-fill,minmax(105px,1fr));gap:.6rem}
.tile{min-height:95px;border-radius:16px;font-size:.85rem;overflow-wrap:anywhere;padding:.4rem}
.progress{height:14px;background:var(--line);border-radius:99px;overflow:hidden}
.progress i{display:block;height:100%;background:linear-gradient(90deg,var(--mor),var(--tur),var(--mer));transition:width .6s}
details{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:.8rem 1rem;margin:.55rem 0}
summary{cursor:pointer;font-weight:800}
.badge{text-align:center}.badge.off{filter:grayscale(1);opacity:.5}
ul{padding-left:1.2rem}
#a11y{position:fixed;right:12px;bottom:70px;z-index:30;width:min(290px,calc(100vw - 24px));display:none}
#a11y.open{display:block}#a11y button{width:100%;margin-top:.4rem}
#a11yBtn{position:fixed;right:12px;bottom:12px;z-index:30}
#toast{position:fixed;left:50%;bottom:80px;transform:translateX(-50%);background:var(--ink);color:var(--bg);padding:.6rem 1.1rem;border-radius:99px;display:none;z-index:40;max-width:90vw;text-align:center}
footer{background:var(--card);border-top:1px solid var(--line);padding:2rem 16px 90px;text-align:center}
</style>
</head>
<body>
<a class="skip" href="#icerik" onclick="event.preventDefault();document.getElementById('icerik').focus()">İçeriğe geç</a>
<header><div class="bar">
<a class="logo" href="#ana"><svg width="38" height="38" viewBox="0 0 40 40" aria-hidden="true"><defs><linearGradient id="lg" x2="1" y2="1"><stop stop-color="#7b52d9"/><stop offset=".55" stop-color="#14b8a6"/><stop offset="1" stop-color="#ff6f61"/></linearGradient></defs><rect width="40" height="40" rx="13" fill="url(#lg)"/><path d="M7 27Q20 3 33 27M13 28Q20 15 27 28" fill="none" stroke="#fff" stroke-width="3" stroke-linecap="round"/><circle cx="20" cy="30" r="2.6" fill="#fff"/></svg>Seslerin Ötesinde</a>
<button id="menuBtn" class="ghost" aria-expanded="false">☰ Menü</button>
<nav id="nav" aria-label="Ana menü"></nav>
</div></header>
<main id="icerik" tabindex="-1"></main>
<footer><b>Seslerin Ötesinde</b><p class="soft">Her işaret bir anlam, her iletişim bir köprü.</p><p><a href="#kaynakca">Kaynakça</a> · <a href="#hakkimizda">Hakkımızda</a> <span id="gh"></span></p><p class="soft">Eğitim ve farkındalık amaçlı öğrenci projesidir. Resmî kurum sitesi değildir.</p></footer>
<button id="a11yBtn" aria-expanded="false">⚙️ Erişilebilirlik</button>
<div id="a11y" class="card" role="dialog" aria-label="Erişilebilirlik ayarları">
<h3>Görünüm ayarları</h3>
<button data-a="theme">🌙 Gece / gündüz</button><button data-a="hc">◐ Yüksek kontrast</button><button data-a="plus">A+ Yazıyı büyüt</button><button data-a="minus">A− Yazıyı küçült</button><button data-a="readable">Aa Okunaklı yazı</button><button data-a="calm">⏸ Animasyonları durdur</button><button data-a="reset" class="ghost">Ayarları sıfırla</button>
</div>
<div id="toast" role="status" aria-live="polite"></div>

<script>
"use strict";
/* =====================================================
   1) SENİN DÜZENLEYECEĞİN ALAN
   ===================================================== */
const AYAR = {
  github: ""   // Örnek: "https://github.com/kullaniciadin"
};
/* İŞARET ADRESLERİ
   Kelimenin işaretini gösteren sayfayı bul, adresini kopyala ve tırnakların arasına yapıştır.
   Adres girilen kartta "İşarete git" düğmesi çıkar. Boş kalanlar sözlüğün ana sayfasını açar. */
const LINKLER = {
  "Merhaba": "",
  "Günaydın": "",
  "Teşekkür etmek": "",
  "Özür dilemek": "",
  "Hoş geldin": "",
  "Görüşürüz": "",
  "Evet": "",
  "Hayır": "",
  "Yardım": "",
  "Su": "",
  "Yemek": "",
  "Anne": "",
  "Baba": "",
  "Aile": "",
  "Ev": "",
  "Okul": "",
  "Öğretmen": "",
  "Doktor": "",
  "Hastane": "",
  "İlaç": "",
  "Ağrı": "",
  "Acil": "",
  "Para": "",
  "Bugün": "",
};

/* =====================================================
   2) İÇERİK
   ===================================================== */
const SOZLUK="https://tidsozluk.aile.gov.tr/";
const KAT = {
"Selamlaşma":["🌞",[["Merhaba","Karşılaşınca kullanılan selamlaşma sözü.","🌞"],["Günaydın","Sabah selamı.","🌅"],["Teşekkür etmek","Memnuniyet ve minnet bildirmek.","💐"],["Özür dilemek","Bir hata için bağışlanma istemek.","🕊️"],["Hoş geldin","Gelen kişiyi karşılama sözü.","🚪"],["Görüşürüz","Ayrılırken söylenen söz.","🌙"]]],
"Aile":["🏡",[["Anne","Kadın ebeveyn.","👩"],["Baba","Erkek ebeveyn.","👨"],["Kardeş","Aynı anne veya babadan olan kişi.","🧒"],["Bebek","Çok küçük çocuk.","👶"],["Aile","Birbirine bağlı yakınlar topluluğu.","👪"]]],
"Hayvanlar":["🐾",[["Kedi","Evcil bir hayvan.","🐱"],["Köpek","Sadakatiyle bilinen evcil hayvan.","🐶"],["Kuş","Kanatlı hayvan.","🐦"],["Balık","Suda yaşayan hayvan.","🐟"],["At","Binek hayvanı.","🐴"]]],
"Yiyecek ve İçecek":["🍎",[["Su","Temel içecek.","💧"],["Ekmek","Temel besin.","🍞"],["Çay","Sıcak içecek.","🍵"],["Elma","Bir meyve.","🍎"],["Süt","Beyaz renkli içecek.","🥛"],["Yemek","Yenilen besin.","🍲"]]],
"Okul ve Eğitim":["🎓",[["Okul","Eğitim verilen kurum.","🏫"],["Öğretmen","Ders veren kişi.","👩‍🏫"],["Öğrenci","Eğitim alan kişi.","🎒"],["Kitap","Okunan eser.","📚"],["Sınav","Bilgiyi ölçme.","📝"]]],
"Meslekler":["💼",[["Doktor","Hastaları tedavi eden kişi.","🩺"],["Hemşire","Sağlık bakımı veren kişi.","🏥"],["Polis","Güvenlik görevlisi.","🚓"],["Sosyal hizmet uzmanı","Birey, aile ve topluluklara destek veren meslek elemanı.","🤝"],["Tercüman","Diller arasında çeviri yapan kişi.","🗣️"]]],
"Günlük Yaşam":["☀️",[["Ev","Yaşanılan yer.","🏠"],["Para","Alışveriş aracı.","💰"],["Yardım","Destek olma.","🛟"],["Evet","Onaylama sözü.","✅"],["Hayır","Reddetme sözü.","❌"],["Otobüs","Toplu taşıma aracı.","🚌"]]],
"Zaman":["⏰",[["Bugün","İçinde bulunulan gün.","📅"],["Yarın","Bugünden sonraki gün.","⏭️"],["Dün","Bugünden önceki gün.","⏮️"],["Saat","Zaman birimi veya ölçeri.","⏰"],["Hafta","Yedi günlük süre.","🗓️"]]],
"Duygular":["💗",[["Mutlu","Sevinç duyan.","😊"],["Üzgün","Üzüntü duyan.","😢"],["Korku","Tehlike karşısında duyulan duygu.","😨"],["Öfke","Kızgınlık.","😠"],["Sevgi","Yakınlık ve bağlılık duygusu.","💗"]]],
"Sağlık ve Hastane":["🏥",[["Hastane","Sağlık hizmeti verilen kurum.","🏥"],["İlaç","Tedavide kullanılan madde.","💊"],["Ağrı","Bedende duyulan acı.","🤕"],["Ateş","Vücut sıcaklığının yükselmesi.","🌡️"],["Randevu","Belirli saatte görüşme sözü.","📋"],["Acil","Beklemeden ilgilenilmesi gereken durum.","🚑"]]]
};
const KELIMELER=Object.entries(KAT).flatMap(([k,v])=>v[1].map(w=>({ad:w[0],anlam:w[1],ik:w[2],kat:k})));
const POPULER=["Merhaba", "Günaydın", "Teşekkür etmek", "Özür dilemek", "Hoş geldin", "Görüşürüz", "Evet", "Hayır", "Yardım", "Su", "Yemek", "Anne", "Baba", "Aile", "Ev", "Okul", "Öğretmen", "Doktor", "Hastane", "İlaç", "Ağrı", "Acil", "Para", "Bugün"];

const SOZLER=["Sessizlik, anlamın yokluğu değildir.","Dinlemek yalnızca kulakla olmaz; dikkatle, gözle ve kalple olur.","Erişilebilirlik bir lütuf değil, bir haktır.","Bir dili öğrenmek, bir dünyaya kapı açmaktır.","Göz teması, 'seni görüyorum' demenin en yalın yoludur.","Engel çoğu zaman kişide değil, hazırlıksız bırakılan ortamdadır."];

const SENARYOLAR=[
["Manav","🍉","Sağır bir müşteri tezgâhın önünde bir şey soruyor ama anlayamadın.",["Yüzümü ona dönerim, ürünü göstermesini rica eder, fiyatı yazarak gösteririm.","Sesimi iyice yükseltirim.","Anlamış gibi başımı sallarım."],"Görsel ve yazılı destek, yanlış anlamayı azaltır.","Bağırma; anlamadığın hâlde anlamış gibi yapma.",["Elma","Para","Evet"]],
["Restoran","🍽️","Sağır bir müşteri sipariş vermek istiyor. Nasıl iletişim kurarsın?",["Karşısına geçip menüyü gösterir, tercih ettiği iletişim yolunu izlerim.","Yanındaki arkadaşına 'Ne istiyor?' diye sorarım.","Arkam dönükken seslenirim."],"Doğrudan müşterinin kendisiyle iletişim kurmak saygının temelidir.","Kişiyi yok sayıp yanındakiyle konuşma.",["Su","Çay","Yemek"]],
["Hastane","🏥","Danışmada sağır bir hasta bekliyor; sırası sesli anonsla çağrılacak.",["Görüş alanına girip sırasını yazılı olarak bildirir, tercüman ihtiyacını sorarım.","Adını birkaç kez yüksek sesle okurum.","Çocuğundan her şeyi çevirmesini isterim."],"Sağlık bilgisi hassastır. Doğru anlaşılma için yetkin tercüman desteği gerekir.","Çocukları sağlık görüşmesinde tercüman yapma; onay formunu açıklamadan imzalatma.",["Ağrı","İlaç","Acil"]],
["Okul","🏫","Sınıfında sağır bir arkadaşın var ve grup ödevi konuşuluyor.",["Sırayla konuşulmasını sağlar, yüzümüzü ona döner ve ortak yazılı not tutarız.","Konuşma bitince kısaca özetleriz, yeter.","Ona kolay olsun diye görev vermeyiz."],"Eşit katılım, karar anında bilgiye erişebilmektir.","Dışarıda bırakma; onun yerine karar verme.",["Okul","Öğrenci","Kitap"]],
["Toplu Taşıma","🚌","Durak anonsla değişti; sağır bir yolcu fark etmedi.",["Omzuna hafifçe dokunup telefonuma yazdığım bilgiyi gösteririm.","Arkasından seslenirim.","Kolundan çekip indiririm."],"Hafif dokunuş ve kısa yazılı bilgi hem güvenli hem anlaşılırdır.","Aniden çekme veya arkadan korkutma.",["Otobüs","Bugün","Yardım"]],
["Belediye","🏛️","Bir vatandaş başvuru yapacak ve işaret diliyle anlatıyor.",["Tercih ettiği yolu sorar, AİLEM görüntülü tercümanlık gibi destekleri öneririm.","Yarın bir yakınıyla gelmesini söylerim.","Formu işaretleyip imza yerini gösteririm."],"Kamu hizmetine bağımsız erişim bir haktır.","Başvuruyu yakını olmadığı için erteleme.",["Tercüman","Yardım","Teşekkür etmek"]],
["Alışveriş Merkezi","🛍️","Kasada sağır bir müşteriye kampanya anlatman gerekiyor.",["Ekranda veya kâğıtta kısa ve açık biçimde gösteririm.","Hızlıca anlatıp sıradakine geçerim.","Ağzımı abartılı oynatarak konuşurum."],"Kısa, net yazılı bilgi seçimi kişiye bırakır.","Abartılı ağız hareketi dudak okumayı zorlaştırabilir.",["Para","Evet","Hayır"]],
["Banka","🏦","Güvenlik doğrulaması telefonla yapılmak isteniyor; müşteri sağır.",["Erişilebilir (görüntülü veya yazılı) kanalı yetkiliden talep ederim.","Şifresini bir tanıdığına söylemesini öneririm.","İşlemin yapılamayacağını söyleyip gönderirim."],"Erişilebilir kanal, gizliliği ve bağımsızlığı korur.","Gizli bilgileri üçüncü kişiye söylettirme.",["Para","Yardım","Randevu"]]
];

const IFADELER=[["Dünyada tek bir ortak işaret dili vardır.",false,"Ülkelerin farklı işaret dilleri vardır."],["Türk İşaret Dili'nin kendine özgü dil bilgisi vardır.",true,"TİD doğal bir dildir."],["Türk İşaret Dili parmak alfabesinde iki el kullanılır.",true,"TİD parmak alfabesi çift el temellidir."],["Her sağır kişi dudak okuyarak her şeyi anlar.",false,"Dudak okuma sınırlıdır ve kişiden kişiye değişir."],["Konuşurken yüzümü kapatmamam iletişimi kolaylaştırır.",true,"Yüz ve ağız görünür olmalıdır."],["İşaret dilinde yüz ifadeleri önemsizdir.",false,"Yüz ifadeleri anlamın ve dil bilgisinin parçasıdır."],["Tercüman varken sağır kişinin kendisine hitap edilmelidir.",true,"Tercüman iletişim köprüsüdür, muhatap kişidir."]];
const TEST=[["Türk İşaret Dili'nin kısaltması hangisidir?",["TİD","ASL","BSL"],"TİD"],["5378 sayılı Engelliler Hakkında Kanun hangi yıl kabul edildi?",["2005","1990","2018"],"2005"],["Güncel TİD Sözlüğü'nü hangi kurum sunuyor?",["Aile ve Sosyal Hizmetler Bakanlığı","Ulaştırma Bakanlığı","Tarım Bakanlığı"],"Aile ve Sosyal Hizmetler Bakanlığı"],["Dünya Kulak ve İşitme Günü hangi tarihtir?",["3 Mart","1 Mayıs","10 Kasım"],"3 Mart"],["Uluslararası İşaret Dilleri Günü hangi tarihtir?",["23 Eylül","23 Nisan","5 Haziran"],"23 Eylül"],["Sağır birinin dikkatini çekmek için uygun yol hangisi?",["Görüş alanında el sallamak","Bağırmak","Bir şey fırlatmak"],"Görüş alanında el sallamak"],["AİLEM ne sunar?",["Görüntülü işaret dili tercümanlığı desteği","Kargo takibi","Hava durumu"],"Görüntülü işaret dili tercümanlığı desteği"],["WHO'ya göre 2050'de kaç kişinin engelleyici düzeyde işitme kaybı yaşayacağı tahmin ediliyor?",["700 milyondan fazla","7 milyon","70 bin"],"700 milyondan fazla"]];

const MITLER=[["İşaret dili evrenseldir.","Ülkelerin farklı işaret dilleri vardır. TİD, Amerikan İşaret Dili'nden ve diğerlerinden ayrı bir dildir."],["İşaret dili yalnızca el hareketidir.","El biçimi, hareket, yer, yüz ifadesi ve beden birlikte anlam kurar."],["İşaret dili, Türkçenin ellerle söylenmiş hâlidir.","TİD'in kendine özgü dil bilgisi ve cümle yapısı vardır."],["Her sağır kişi dudak okur.","Dudak okuma sınırlıdır; beceri kişiden kişiye değişir."],["Her sağır kişi yazılı Türkçeyi rahat okur.","TİD kullanan biri için Türkçe ikinci dil olabilir. Kısa ve açık yaz, anlaşıldığını nazikçe kontrol et."],["İşitme cihazı veya implant her şeyi çözer.","Sağladığı yarar kişiden kişiye değişir."],["Bağırırsam beni daha iyi anlar.","Bağırmak ağız şeklini ve yüz ifadesini bozar. Görsel veya yazılı yol kullan."],["Herkes için doğru ifade aynıdır.","Bazı kişiler kendini dil ve kültür kimliğiyle 'Sağır' olarak tanımlar. Kişinin tercih ettiği ifadeye uy."],["Yakını varsa tercümana gerek yoktur.","Sağlık ve hukuk gibi konularda yetkin tercüman, doğruluk ve gizlilik için önemlidir."],["İşaret dili öğrenmek çocuğun gelişimine engeldir.","İşaret dili tam bir dildir; çocuğun ve ailesinin iletişime erken erişimi önemlidir."]];
const dy=()=>`<div class="grid">${MITLER.map(x=>`<div class="card lift"><p><span class="tag">✗ Yanlış</span></p><p><b>${x[0]}</b></p><p><span class="tag ok">✓ Doğru</span></p><p>${x[1]}</p></div>`).join("")}</div>`;
const ZORLUK=[["🏥","Sağlıkta anlaşamamak","Şikâyetini anlatmakta ve tedaviyi anlamakta zorlanabilir.","Tercüman ihtiyacını sor, yazılı bilgi ver, sırayı görsel olarak bildir."],["📢","Sesli anonslar","Sıra, durak veya peron değişikliğini kaçırabilir.","Ekran kullan; kişiye görsel veya yazılı haber ver."],["📞","Telefona bağlı işlemler","Banka ve kurum doğrulamaları sesli aramayla yapılınca işlem tıkanır.","Görüntülü veya yazılı kanal sun; kurumdan bunu talep et."],["🎓","Derse erişim","Hızlı anlatım ve sırasız konuşma takibi zorlaştırır.","Yazılı materyal, altyazı, tercüman ve görsel anlatım sağla."],["💼","İş hayatı","Toplantılarda bilgiden ve karardan uzak kalabilir.","Gündemi önceden paylaş, not tut, sırayla konuşun."],["📺","Altyazısız içerik","Haber, video ve duyurulara ulaşamaz.","Altyazı ve işaret dili çevirisi ekle."],["🧍","Sohbetten dışlanma","Grup içinde yalnız kalabilir.","Yüzünü göster, konuyu belirt, 'boş ver' deme."],["🏷️","Önyargı ve acıma","Yetenekleri küçümsenebilir.","Kararlarına saygı duy, doğrudan kendisiyle konuş."]];
const ACIL=[["🚑 Biri aniden rahatsızlandı",["112'yi ara veya yanındakinden aramasını iste.","Sağır kişinin görüş alanında kal, kısa yazıyla ne olduğunu anlat.","Görevlilere kişinin sağır olduğunu söyle."]],["🆘 Sağır bir kişinin kendisi acil yardım istiyor",["ESİM veya Engelsiz 112 uygulamasından görüntülü ya da yazılı ulaşabilir.","Yanındaysan 112'yi sen ara; konumu ve durumu bildir.","Yapacaklarını ona yazarak anlat."]],["🌍 Deprem veya yangın",["Sesli uyarıyı duymayabilir: görüş alanına girip dokunarak haber ver.","Çök-kapan-tutun veya çıkış yönünü işaretle ve yazıyla göster.","Işığı yakıp söndürmek dikkat çekebilir (yalnızca elektrik güvenliyse; gaz kokusunda düğmelere dokunma).","Çantada düdük, fener, kâğıt, kalem ve iletişim kartı bulundurulabilir."]],["🧭 Kaybolmuş biri",["Sakin ol, göz hizasında dur.","Telefona yazarak veya haritayla sor.","Çocuksa yalnız bırakma; görevliye veya 112'ye haber ver."]],["👮 Resmî işlem veya karakol",["İşaret dili tercümanı talep edilmesine yardımcı ol.","Anlamadığı bir belgeyi imzalamaya zorlama.","Yakınının her şeyi onun yerine yanıtlamasına izin verme."]]];
const ENGEL=[["👁️ Görme engeli",["Kendini adınla tanıt.","İzinsiz tutma; yardım isteyip istemediğini sor.","Yön tarif ederken 'sağında, iki adım ileride' gibi net konuş.","Rehber köpeği çalışırken sevme."]],["♿ Bedensel engel",["Tekerlekli sandalyeyi izinsiz itme veya yaslanma.","Uzun konuşmada göz hizasına gel.","Rampa, asansör ve engelli park yerini işgal etme."]],["🧩 Otizm",["Kısa ve net cümleler kur.","Yanıt için zaman tanı.","Ses ve ışık yoğunluğu rahatsız edebilir; sakin bir alan öner."]],["🧠 Zihinsel engel",["Sade dil kullan, bilgiyi adım adım ver.","Yaşına uygun davran; çocuk gibi konuşma.","Kararlarına katılmasını destekle."]],["🗨️ Konuşma güçlüğü",["Sözünü kesme, cümlesini tamamlama.","Anlamadıysan tekrar etmesini veya yazmasını rica et."]]];

/* =====================================================
   3) KAYIT
   ===================================================== */
const BOS={ad:"",puan:0,ogr:[],fav:[],sen:[],oyun:{},test:0,gun:{},gunSoru:""};
const depo={al(k,v){try{return JSON.parse(localStorage.getItem(k))||v}catch(e){return v}},yaz(k,v){try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}}};
let S=Object.assign(structuredClone(BOS),depo.al("so_veri",{}));
let A=Object.assign({theme:"light",hc:false,size:100,readable:false,calm:false},depo.al("so_ayar",{}));
const $=s=>document.querySelector(s), $$=s=>[...document.querySelectorAll(s)];
const E=s=>String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const kar=a=>{a=[...a];for(let i=a.length-1;i>0;i--){const j=Math.random()*(i+1)|0;[a[i],a[j]]=[a[j],a[i]]}return a};
const bugun=()=>{const d=new Date();return d.getFullYear()+"-"+String(d.getMonth()+1).padStart(2,"0")+"-"+String(d.getDate()).padStart(2,"0")};
const gunNo=()=>Math.floor((Date.now()-new Date().getTimezoneOffset()*6e4)/864e5);
const kaydet=()=>depo.yaz("so_veri",S);
function puan(n){S.puan+=n;S.gun[bugun()]=(S.gun[bugun()]||0)+n;kaydet()}
let tT;function bildir(m){const t=$("#toast");t.textContent=m;t.style.display="block";clearTimeout(tT);tT=setTimeout(()=>t.style.display="none",2800)}
function ayarUygula(){const h=document.documentElement;h.dataset.theme=A.theme;h.classList.toggle("hc",A.hc);h.classList.toggle("readable",A.readable);h.classList.toggle("calm",A.calm);h.style.fontSize=A.size+"%";depo.yaz("so_ayar",A)}

function kart(w){const f=S.fav.includes(w.ad),o=S.ogr.includes(w.ad);
 return `<article class="card"><span class="big float" aria-hidden="true">${w.ik}</span><h3>${E(w.ad)}</h3><p>${E(w.anlam)}</p><p class="soft">${E(w.kat)}</p>
 <div class="row">${/^https:\/\//.test(LINKLER[w.ad]||"")?`<a class="btn" target="_blank" rel="noopener" href="${E(LINKLER[w.ad])}">▶ İşarete git</a>`:`<a class="btn" target="_blank" rel="noopener" href="${SOZLUK}" data-kopya="${E(w.ad)}">🔍 Sözlükte ara</a>`}<button class="ghost" data-fav="${E(w.ad)}" aria-pressed="${f}">${f?"★ Favoride":"☆ Favori"}</button><button class="ghost" data-ogr="${E(w.ad)}" aria-pressed="${o}">${o?"✓ Öğrenildi":"Öğrendim"}</button></div></article>`}

function sahne(ik,durum){const b=durum===null?"?":durum?"✓":"!";const r=durum===null?"#7b52d9":durum?"#0f9f9a":"#d9536a";
 const kisi=(x,c,c2)=>`<circle cx="${x}" cy="105" r="30" fill="#f2c4a0"/><path d="M${x-31} 102q4-45 40-34q27 6 22 34q-30-5-40-20q-6 15-22 20" fill="${c2}"/><circle cx="${x-10}" cy="108" r="3" fill="#222"/><circle cx="${x+10}" cy="108" r="3" fill="#222"/><path d="M${x-10} ${durum===false?124:119}q10 ${durum===false?-8:9} 20 0" stroke="#222" stroke-width="2.5" fill="none"/><path d="M${x-45} 230q0-90 45-90t45 90z" fill="${c}"/>`;
 return `<svg class="scene" viewBox="0 0 400 230" role="img" aria-label="İki kişinin iletişim sahnesi"><g class="person">${kisi(85,"#7b52d9","#3b2a55")}</g><g class="person p2">${kisi(315,"#0f9f9a","#7a3b2e")}</g><g class="bubble pop"><rect x="155" y="25" width="90" height="70" rx="26" fill="${r}"/><path d="M175 90l-12 22 32-18z" fill="${r}"/><text x="200" y="74" text-anchor="middle" font-size="40" fill="#fff" font-weight="800">${b}</text></g><text x="200" y="190" text-anchor="middle" font-size="52">${ik}</text></svg>`}

/* =====================================================
   4) SAYFALAR
   ===================================================== */
const SAYFA={};
const MENU=[["ana","Ana Sayfa"],["akademi","TİD Akademisi"],["senaryolar","Senaryolar"],["oyunlar","Oyunlar"],["iletisim","İletişim"],["zorluk","Zorluklar"],["acil","Zor Durumda"],["pano","İletişim Panosu"],["engel","Engel Rehberi"],["farkindalik","Farkındalık"],["kutuphane","Kütüphane"],["panel","Panelim"],["hakkimizda","Hakkımızda"],["kaynakca","Kaynakça"]];

SAYFA.ana=m=>{const g=KELIMELER.filter(w=>POPULER.includes(w.ad))[gunNo()%POPULER.length];
m.innerHTML=`<section class="hero"><div><p>Türk İşaret Dili ve erişilebilir iletişim platformu</p><h1>Seslerin Ötesinde</h1><p><b>Her işaret bir anlam, her iletişim bir köprü.</b></p><p class="quote" id="soz" aria-live="off">“${SOZLER[0]}”</p><div class="row"><a class="btn" href="#akademi">Öğrenmeye başla</a><a class="btn alt" href="#senaryolar">Senaryoları dene</a></div></div>
<svg viewBox="0 0 320 300" role="img" aria-label="İki konuşma balonu arasında kurulan köprü"><g class="person"><rect x="20" y="30" width="140" height="100" rx="40" fill="#ffd0a8"/><text x="90" y="100" text-anchor="middle" font-size="50">👀</text></g><g class="person p2"><rect x="165" y="95" width="135" height="100" rx="40" fill="#b8f0e8"/><text x="232" y="164" text-anchor="middle" font-size="50">💬</text></g><path d="M30 265Q160 150 290 265" stroke="#fff" stroke-width="12" fill="none" stroke-linecap="round"/><path d="M80 233v35M160 208v60M240 233v35" stroke="#fff" stroke-width="5"/></svg></section>
<div class="grid">${[[KELIMELER.length,"kelime kartı"],[SENARYOLAR.length,"gerçek hayat senaryosu"],[Object.keys(OYUN).length,"oyun modu"],[PDF.length,"indirilebilir PDF"]].map((x,i)=>`<div class="cat c${i}"><span class="big">${x[0]}</span>${x[1]}</div>`).join("")}</div>
<h2>Günün kelimesi</h2><div class="grid">${kart(g)}<div class="card"><h3>Biliyor muydun?</h3><p>Güncel Türk İşaret Dili Sözlüğü, sıklığı en yüksek 2.000 sözcük/kavramı video tabanlı olarak sunuyor.</p><p>WHO, 2050'ye kadar 700 milyondan fazla kişinin engelleyici düzeyde işitme kaybı yaşayacağını tahmin ediyor.</p><a href="#kaynakca">Kaynakları gör</a></div></div>
<h2>Kolay ve sık ihtiyaç duyulan kelimeler</h2><p class="soft">Günlük iletişim için seçtiğimiz başlangıç listesi (sıklık istatistiği değildir).</p><div class="chips">${POPULER.map(p=>`<button class="ghost" data-git="${p}">${p}</button>`).join("")}</div>
<h2>Platformu keşfet</h2><div class="grid">${[["akademi","📖","TİD Akademisi","Ara, filtrele, favorile."],["senaryolar","🎭","Senaryolar","Doğru yaklaşımı yaşayarak öğren."],["oyunlar","🎮","Oyun Merkezi","Puan topla, rozet kazan."],["iletisim","💬","İletişim Rehberi","Sık yapılan hatalardan kaçın."],["farkindalik","🌍","Farkındalık","Haklar ve bilinmeyenler."],["zorluk","🧗","Zorluklar ve Çözümler","Neler zor, ne yapabiliriz?"],["acil","🆘","Zor Durumda","Adım adım ne yapmalı?"],["pano","📱","İletişim Panosu","Yaz, büyüt, göster."],["engel","♿","Engel Rehberi","Farklı engellerde doğru davranış."],["kutuphane","📥","Kütüphane","PDF kaynakları indir."]].map((x,i)=>`<a class="cat c${i%4}" href="#${x[0]}"><span class="big float">${x[1]}</span><h3>${x[2]}</h3>${x[3]}</a>`).join("")}</div>`;
let i=0;zam=setInterval(()=>{const s=$("#soz");if(s&&!A.calm){s.textContent="“"+SOZLER[++i%SOZLER.length]+"”"}},5000)};

let filtre="Tümü",ara="",tam="";
SAYFA.akademi=m=>{m.innerHTML=`<h2>Türk İşaret Dili Akademisi</h2><p class="soft">Yalnızca TİD esas alınır. İşaretler için karttaki düğmeyi kullan. "Sözlükte ara" kelimeyi kopyalar; sözlüğün arama kutusuna yapıştırabilirsin.</p><div class="card"><h3>⭐ Kolay ve temel kelimeler</h3><p class="soft">Kelimeye dokun, kartı açılsın.</p><div class="chips">${POPULER.map(p=>`<button class="ghost" data-git="${p}">${p}</button>`).join("")}</div></div><label for="ara">Canlı arama</label><input id="ara" type="search" placeholder="Örn. doktor" value="${E(ara)}"><div class="chips" id="chips"></div><p id="say" role="status"></p><div class="grid" id="liste"></div>`;
const ciz=()=>{$("#chips").innerHTML=["Tümü","Favoriler",...Object.keys(KAT)].map(k=>`<button class="${k===filtre?"":"ghost"}" data-kat="${k}" aria-pressed="${k===filtre}">${k}</button>`).join("");
const q=ara.toLocaleLowerCase("tr").trim();const l=KELIMELER.filter(w=>(filtre==="Tümü"||(filtre==="Favoriler"?S.fav.includes(w.ad):w.kat===filtre))&&(tam?w.ad===tam:w.ad.toLocaleLowerCase("tr").includes(q)));
$("#say").textContent=l.length+" kart";$("#liste").innerHTML=l.map(kart).join("")||"<p>Sonuç yok. Farklı bir arama dene veya karttan favori ekle.</p>"};
$("#ara").oninput=e=>{ara=e.target.value;tam="";ciz()};$("#chips").onclick=e=>{const k=e.target.dataset.kat;if(k){filtre=k;tam="";ciz()}};ciz()};

SAYFA.senaryolar=m=>{m.innerHTML=`<h2>Gerçek Hayat Senaryoları</h2><p class="soft">Bir ortam seç, kararını ver. Sahne, seçimine göre değişir.</p><div class="grid">${SENARYOLAR.map((s,i)=>`<button class="cat c${i%4}" data-s="${i}"><span class="big">${s[1]}</span><h3>${s[0]}</h3>${S.sen.includes(i)?"✓ Tamamlandı":"Hikâyeyi başlat"}</button>`).join("")}</div><div id="sah"></div>`;
const ac=i=>{const s=SENARYOLAR[i],sec=kar(s[3]);$("#sah").innerHTML=`<div class="card" style="margin-top:1.2rem"><h3>${s[1]} ${s[0]}</h3><div id="svg">${sahne(s[1],null)}</div><p><b>${s[2]}</b></p>${sec.map(o=>`<button class="opt">${o}</button>`).join("")}<div id="son" aria-live="polite"></div></div>`;
$$("#sah .opt").forEach(b=>b.onclick=()=>{const d=b.textContent===s[3][0];$$("#sah .opt").forEach(x=>{x.disabled=true;if(x.textContent===s[3][0])x.classList.add("good")});if(!d)b.classList.add("bad");$("#svg").innerHTML=sahne(s[1],d);
if(d&&!S.sen.includes(i)){S.sen.push(i);puan(20)}
$("#son").innerHTML=`<h3>${d?"Harika seçim!":"Bir daha düşünelim."}</h3><p><b>Doğru yaklaşım:</b> ${s[3][0]} ${s[4]}</p><p><b>Yapılmaması gereken:</b> ${s[5]}</p><p><b>İlgili kelimeler:</b></p><div class="chips">${s[6].map(k=>`<button class="ghost" data-git="${k}">${k}</button>`).join("")}</div><div class="row"><button id="tek" class="ghost">Tekrar dene</button><button id="son2">Sonraki senaryo →</button></div>`;
$("#tek").onclick=()=>ac(i);$("#son2").onclick=()=>ac((i+1)%SENARYOLAR.length)});
$("#sah").scrollIntoView({behavior:"smooth"})};
$$("[data-s]").forEach(b=>b.onclick=()=>ac(+b.dataset.s))};

/* ---------- OYUNLAR ---------- */
let zam=null;
const KOLAY=KELIMELER;
function bitti(ad,skor,tekrar){clearInterval(zam);S.oyun[ad]=(S.oyun[ad]||0)+1;if(ad==="Çoktan Seçmeli TİD Testi")S.test++;kaydet();
 $("#alan").innerHTML=`<div class="card pop"><span class="big">🏆</span><h3>${ad} tamamlandı</h3><p>Bu tur: <b>${skor}</b> puan</p><button id="yine">Tekrar oyna</button></div>`;$("#yine").onclick=tekrar}
function sorular(ad,liste,sure){let i=0,skor=0,kalan=sure;const A_=$("#alan");const tekrar=()=>OYUN[ad]();
 const sor=()=>{if(i>=liste.length)return bitti(ad,skor,tekrar);const q=liste[i];A_.innerHTML=`<div class="card"><h3>${ad}</h3><p>Soru ${i+1}/${liste.length} · Puan ${skor} ${sure?`· ⏱ <b id="sn">${kalan}</b> sn`:""}</p>${q.ek||""}<p><b>${q.s}</b></p>${kar(q.o).map(o=>`<button class="opt">${o}</button>`).join("")}<p id="gb" aria-live="polite"></p></div>`;
 $$("#alan .opt").forEach(b=>b.onclick=()=>{const d=b.textContent===q.d;$$("#alan .opt").forEach(x=>{x.disabled=true;if(x.textContent===q.d)x.classList.add("good")});if(d){skor+=10;puan(10)}else b.classList.add("bad");$("#gb").innerHTML=(d?"✅ Doğru! ":"❌ Yanlış. Doğrusu: "+q.d+". ")+(q.a||"")+"<br>";const n=document.createElement("button");n.textContent="Devam →";n.onclick=()=>{i++;sor()};$("#gb").append(n)})};
 sor();if(sure)zam=setInterval(()=>{kalan--;const e=$("#sn");if(e)e.textContent=kalan;if(kalan<=0)bitti(ad,skor,tekrar)},1000)}
function eslestir(ad,ciftler,acik){let sec=null,kalan=ciftler.length,skor=0,kilit=false;
 const k=kar(ciftler.flatMap((c,i)=>[{i,t:c[0]},{i,t:c[1]}]));
 $("#alan").innerHTML=`<div class="card"><h3>${ad}</h3><p id="gb" aria-live="polite">${acik?"Bir kelimeyi ve anlamını seç.":"Kartları çevirip kelime ile anlamını eşleştir."}</p><div class="tiles">${k.map((c,n)=>`<button class="tile ghost" data-n="${n}" aria-label="Kart ${n+1}">${acik?c.t:"❔"}</button>`).join("")}</div></div>`;
 $$("#alan .tile").forEach(b=>b.onclick=()=>{const n=+b.dataset.n;if(kilit||b.disabled||sec===b)return;b.textContent=k[n].t;b.removeAttribute("aria-label");b.classList.remove("ghost");if(!sec){sec=b;return}const o=sec;sec=null;
 if(k[+o.dataset.n].i===k[n].i){o.disabled=b.disabled=true;skor+=10;puan(10);$("#gb").textContent="✅ Eşleşti!";if(!--kalan)setTimeout(()=>{if(b.isConnected)bitti(ad,skor,()=>OYUN[ad]())},600)}
 else{kilit=true;$("#gb").textContent="❌ Eşleşmedi, tekrar dene.";setTimeout(()=>{[o,b].forEach((x,j)=>{x.classList.add("ghost");if(!acik){x.textContent="❔";x.setAttribute("aria-label","Kart "+(+x.dataset.n+1))}});kilit=false},900)}})}
function yazmali(ad,karisik){let i=0,skor=0;const l=kar(KOLAY.filter(w=>!w.ad.includes(" "))).slice(0,5);
 const sade=s=>s.toLocaleLowerCase("tr").trim();
 const sor=()=>{if(i>=l.length)return bitti(ad,skor,()=>OYUN[ad]());const w=l[i];let h=w.ad.toLocaleUpperCase("tr"),x=h;for(let t=0;t<20&&x===h;t++)x=kar([...h]).join("");
 $("#alan").innerHTML=`<div class="card"><h3>${ad}</h3><p>${i+1}/${l.length} · Puan ${skor}</p><span class="big float">${w.ik}</span><p><b>İpucu:</b> ${w.anlam}</p>${karisik?`<p class="big">${x}</p>`:`<p class="big">${h[0]} ${"_ ".repeat(h.length-1)}</p>`}<form id="f" class="row"><label for="c">Cevabın</label><input id="c" required autocomplete="off"><button>Kontrol et</button></form><p id="gb" aria-live="polite"></p></div>`;
 $("#f").onsubmit=e=>{e.preventDefault();const d=sade($("#c").value)===sade(w.ad);if(d){skor+=10;puan(10)}$$("#f input,#f button").forEach(z=>z.disabled=true);$("#gb").textContent=d?"✅ Doğru! ":"❌ Doğrusu: "+w.ad+" ";const n=document.createElement("button");n.textContent="Devam →";n.onclick=()=>{i++;sor()};$("#gb").append(n)}};sor()}
const ifadeSoru=()=>IFADELER.map(f=>({s:f[0],o:["Doğru","Yanlış"],d:f[1]?"Doğru":"Yanlış",a:f[2]}));
const testSoru=()=>TEST.map(t=>({s:t[0],o:t[1],d:t[2]}));
const OYUN={
"Kelime Tahmin":()=>yazmali("Kelime Tahmin",false),
"Hafıza Kartları":()=>eslestir("Hafıza Kartları",kar(KOLAY).slice(0,6).map(w=>[w.ik+" "+w.ad,w.anlam]),false),
"Doğru Cevabı Bul":()=>sorular("Doğru Cevabı Bul",kar(ifadeSoru())),
"Kelime Eşleştirme":()=>eslestir("Kelime Eşleştirme",kar(KOLAY).slice(0,5).map(w=>[w.ad,w.anlam]),true),
"Çoktan Seçmeli TİD Testi":()=>sorular("Çoktan Seçmeli TİD Testi",kar(testSoru())),
"Süreli Yarışma":()=>sorular("Süreli Yarışma",kar([...testSoru(),...ifadeSoru()]),60),
"Karışık Kelimeler":()=>yazmali("Karışık Kelimeler",true),
"Günün Sorusu":()=>{const h=[...testSoru(),...ifadeSoru()],q=h[gunNo()%h.length];if(S.gunSoru===bugun()){$("#alan").innerHTML=`<div class="card"><h3>Günün sorusunu bugün yanıtladın ✓</h3><p>${q.s}</p><p><b>Cevap:</b> ${q.d}</p><p>Yarın yeni soruda görüşürüz.</p></div>`;return}
 sorular("Günün Sorusu",[q]);$$("#alan .opt").forEach(b=>b.addEventListener("click",()=>{S.gunSoru=bugun();kaydet()}))}
};
SAYFA.oyunlar=m=>{m.innerHTML=`<h2>Oyun Merkezi</h2><p class="soft">Her doğru cevap puan getirir. Toplam puanın: <b id="tp">${S.puan}</b></p><div class="grid">${Object.keys(OYUN).map((o,i)=>`<button class="cat c${i%4}" data-o="${o}"><span class="big">${["🔍","🧠","🎯","🧩","📋","⏱️","🔀","🌟"][i]}</span><h3>${o}</h3></button>`).join("")}</div><div id="alan" style="margin-top:1.2rem"></div>`;
$$("[data-o]").forEach(b=>b.onclick=()=>{clearInterval(zam);OYUN[b.dataset.o]();$("#alan").scrollIntoView({behavior:"smooth"})})};

const akor=l=>l.map(x=>`<details><summary>${x[0]}</summary><p>${x[1]}</p></details>`).join("");
SAYFA.iletisim=m=>{m.innerHTML=`<h2>Doğru İletişim Rehberi</h2><p class="soft">En iyi kural: varsayma, sor.</p><div class="grid">${[["👋","Dikkat çekmek","Görüş alanına gir, el salla veya omzuna hafifçe dokun."],["❓","Tercihi sormak","İşaret dili mi, yazı mı, dudak okuma mı? Kararı kişiye bırak."],["✍️","Yazılı iletişim","Kısa, açık cümle kur. Telefon notu kullanabilirsin."],["🗣️","Tercümanın rolü","Tercümana değil, sağır kişiye bakarak konuş."],["😊","Yüz ve beden","İşaret dilinde yüz ifadesi anlamın parçasıdır. Göz temasını koru."],["💡","Ortam","Yüzün aydınlık olsun; ağzını kapatma; arkanı dönme."]].map(x=>`<div class="card lift"><span class="big">${x[0]}</span><h3>${x[1]}</h3><p>${x[2]}</p></div>`).join("")}</div>
<h2>Yaygın iletişim hataları</h2>${akor([["Bağırarak konuşmak","İşitmeyi sağlamaz, yüz ifadesini sertleştirir."],["“Boş ver, önemli değil” demek","Kişiyi sohbetin dışında bırakır. Başka yolla yeniden anlat."],["Yakınıyla konuşup kişiyi yok saymak","Muhatap kişinin kendisidir."],["Aynı anda herkesin konuşması","Sırayla konuşmak takibi mümkün kılar."]])}
<h2>Devamı</h2><div class="row"><a class="btn" href="#zorluk">Zorluklar ve çözümler</a><a class="btn ghost" href="#acil">Zor durumda ne yapmalı?</a></div>`};
SAYFA.farkindalik=m=>{m.innerHTML=`<h2>Farkındalık Merkezi</h2><h3>Yanlış bilinenler ve doğruları</h3>${dy()}
<h2>Haklar ve eşit katılım</h2><div class="grid">${[["⚖️","Ayrımcılık yasağı","5378 sayılı Kanun (md. 4/A) engelliliğe dayalı her türlü ayrımcılığı yasaklar."],["🎓","Eğitim hakkı","5378 sayılı Kanun md. 15'e göre hiçbir gerekçeyle engellilerin eğitim alması engellenemez."],["🤲","İşaret dili","Aynı madde, eğitim ve iletişim için Türk işaret dili sisteminin oluşturulmasını düzenler."],["🧒","Çocuk hakları","BM Çocuk Haklarına Dair Sözleşme md. 23 engelli çocukların onurlu yaşamını ve topluma etkin katılımını, md. 28 eğitim hakkını ele alır."],["🌍","Engelli hakları","BM Engelli Haklarına İlişkin Sözleşme md. 9 erişilebilirlik, md. 24 eğitim, md. 30 kültürel yaşama katılım üzerinedir."],["🤝","Sosyal hizmet","Sosyal hizmet; kişinin kendi kararlarını destekler, hak ve hizmetlere erişim için köprü kurar."]].map(x=>`<div class="card lift"><span class="big">${x[0]}</span><h3>${x[1]}</h3><p>${x[2]}</p></div>`).join("")}</div>
<h2>Destek kanalları</h2><div class="card"><ul><li><a target="_blank" rel="noopener" href="https://ailemtid.aile.gov.tr/">AİLEM Engelsiz İletişim Merkezi</a>: görüntülü işaret dili tercümanlığı desteği</li><li><a target="_blank" rel="noopener" href="https://alo183.aile.gov.tr/">ALO 183 Sosyal Destek</a></li><li><a target="_blank" rel="noopener" href="https://www.turkiye.gov.tr/e-devlette-engel-yok">e-Devlet'te Engel Yok</a></li><li>Acil durum: 112 / ESİM uygulaması</li></ul></div>
<h2>Önemli günler</h2><div class="card"><p>📅 3 Mart: Dünya Kulak ve İşitme Günü</p><p>📅 23 Eylül: Uluslararası İşaret Dilleri Günü</p></div>`};

const madde=l=>`<div class="grid">${l.map(x=>`<div class="card lift"><h3>${x[0]}</h3><ul>${x[1].map(y=>`<li>${y}</li>`).join("")}</ul></div>`).join("")}</div>`;
SAYFA.zorluk=m=>{m.innerHTML=`<h2>En çok zorlanılan konular ve çözümler</h2><p class="soft">Genel örneklerdir; sıralama veya istatistik değildir. Herkesin deneyimi farklıdır.</p><div class="grid">${ZORLUK.map(x=>`<div class="card lift"><span class="big">${x[0]}</span><h3>${x[1]}</h3><p>${x[2]}</p><p><span class="tag ok">Çözüm</span> ${x[3]}</p></div>`).join("")}</div><div class="card" style="margin-top:1rem"><h3>Araştırmadan bir not</h3><p>Kuzey Kıbrıs'ta işitme kaybı olan 20 kişiyle yapılan nitel bir araştırmada katılımcılar hastane, devlet dairesi, banka, restoran ve kafelerde iletişim sorunu yaşadıklarını belirtti. Küçük örneklem olduğu için herkese genellenemez.</p><a href="#kaynakca">Kaynakça</a></div>`};
SAYFA.acil=m=>{m.innerHTML=`<h2>Zor durumda ne yapmalı?</h2><p class="card"><b>Hayati tehlikede 112.</b> Bu sayfa genel bilgidir; ilk yardım eğitiminin yerini tutmaz.</p>${madde(ACIL)}<div class="row" style="margin-top:1rem"><a class="btn" href="#pano">İletişim panosunu aç</a></div>`};
SAYFA.engel=m=>{m.innerHTML=`<h2>Engel Rehberi</h2><p class="soft">Genel görgü önerileri. En iyi yol her zaman kişiye sormaktır.</p>${madde(ENGEL)}`};
const HAZIR=["Merhaba, size nasıl yardımcı olabilirim?","Yardıma ihtiyacınız var mı?","Yazarak anlaşalım mı?","İşaret dili tercümanı ister misiniz?","Sıranız geldi.","Lütfen burada bekleyin.","112'yi arıyorum.","Ben sağırım. Lütfen yazarak anlatın.","Teşekkür ederim."];
SAYFA.pano=m=>{m.innerHTML=`<h2>İletişim Panosu</h2><p class="soft">Hazır cümle seç veya kendin yaz; ekranda büyüterek karşındakine göster.</p><div class="chips">${HAZIR.map(h=>`<button class="ghost" data-h="${E(h)}">${h}</button>`).join("")}</div><form id="pf" class="card"><label for="pm">Mesajın</label><input id="pm" maxlength="140" placeholder="Buraya yaz"><p id="ph" role="alert"></p><button>🔍 Büyük göster</button></form>`;
const goster=t=>{const d=document.createElement("dialog");d.id="buyuk";d.style.cssText="width:100vw;height:100vh;max-width:100vw;max-height:100vh;border:0;background:var(--bg);color:var(--ink);padding:24px;text-align:center;overflow:auto";d.innerHTML=`<p style="font:800 clamp(2rem,9vw,5.5rem)/1.25 Nunito,sans-serif;margin:12vh 0 2rem;overflow-wrap:anywhere">${E(t)}</p><button>Kapat</button>`;document.body.append(d);d.querySelector("button").onclick=()=>d.close();d.onclose=()=>d.remove();d.showModal()};
$$("[data-h]").forEach(b=>b.onclick=()=>goster(b.dataset.h));$("#pf").onsubmit=e=>{e.preventDefault();const v=$("#pm").value.trim();if(!v){$("#ph").textContent="Önce bir mesaj yaz.";return}$("#ph").textContent="";goster(v)}};

/* ---------- PDF (kütüphanesiz, Türkçe karakter destekli) ---------- */
function tuval(){const c=document.createElement("canvas");c.width=1240;c.height=1754;const x=c.getContext("2d");x.fillStyle="#fffdf9";x.fillRect(0,0,1240,1754);return[c,x]}
function bant(x,baslik){const g=x.createLinearGradient(0,0,1240,0);g.addColorStop(0,"#5b36b8");g.addColorStop(.55,"#0f8f93");g.addColorStop(1,"#d9536a");x.fillStyle=g;x.fillRect(0,0,1240,220);x.fillStyle="#fff";x.textAlign="left";x.font="bold 30px Georgia";x.fillText("Seslerin Ötesinde",80,75);let f=52;do{x.font="bold "+f+"px Georgia";f-=2}while(x.measureText(baslik).width>1080);x.fillText(baslik,80,160)}
function sar(x,t,w){const o=[];let s="";for(const k of t.split(" ")){const d=s?s+" "+k:k;if(x.measureText(d).width>w&&s){o.push(s);s=k}else s=d}o.push(s);return o}
function pdfBelge(baslik,bloklar){const sayfalar=[];let c,x,y;const yeni=()=>{[c,x]=tuval();bant(x,baslik);y=310;sayfalar.push(c)};yeni();
 for(const [b,t] of bloklar){x.font="26px Arial";const s=sar(x,t,1080);const h=70+s.length*40;if(y+h>1640)yeni();x.fillStyle="#5b36b8";x.font="bold 30px Georgia";x.fillText(b,80,y,1080);x.fillStyle="#221d3d";x.font="26px Arial";s.forEach((l,i)=>x.fillText(l,80,y+46+i*40));y+=h+30}
 sayfalar.forEach((p,i)=>{const q=p.getContext("2d");q.fillStyle="#5d5878";q.font="20px Arial";q.fillText("Eğitim amaçlıdır. TİD sözlüğü: tidsozluk.aile.gov.tr",80,1705);q.fillText((i+1)+" / "+sayfalar.length,1110,1705)});return sayfalar}
function pdfIndir(ad,sayfalar,yatay){const W=yatay?842:595,H=yatay?595:842;const enc=new TextEncoder();const parca=[];let n=0;const ofs=[];const ekle=d=>{const b=typeof d==="string"?enc.encode(d):d;parca.push(b);n+=b.length};
 const nesne=(i,bas,veri)=>{ofs[i]=n;ekle(i+" 0 obj\n"+bas);if(veri){ekle("\nstream\n");ekle(veri);ekle("\nendstream")}ekle("\nendobj\n")};
 ekle("%PDF-1.4\n");nesne(1,"<</Type/Catalog/Pages 2 0 R>>");nesne(2,`<</Type/Pages/Count ${sayfalar.length}/Kids[${sayfalar.map((_,i)=>(3+i*3)+" 0 R").join(" ")}]>>`);
 sayfalar.forEach((c,i)=>{const p=3+i*3,bin=atob(c.toDataURL("image/jpeg",.92).split(",")[1]),img=Uint8Array.from(bin,z=>z.charCodeAt(0)),ic=`q ${W} 0 0 ${H} 0 0 cm /I Do Q`;
 nesne(p,`<</Type/Page/Parent 2 0 R/MediaBox[0 0 ${W} ${H}]/Resources<</XObject<</I ${p+2} 0 R>>>>/Contents ${p+1} 0 R>>`);nesne(p+1,`<</Length ${ic.length}>>`,ic);nesne(p+2,`<</Type/XObject/Subtype/Image/Width ${c.width}/Height ${c.height}/ColorSpace/DeviceRGB/BitsPerComponent 8/Filter/DCTDecode/Length ${img.length}>>`,img)});
 const x=n,t=3+sayfalar.length*3;ekle(`xref\n0 ${t}\n0000000000 65535 f \n`);for(let i=1;i<t;i++)ekle(String(ofs[i]).padStart(10,"0")+" 00000 n \n");ekle(`trailer\n<</Size ${t}/Root 1 0 R>>\nstartxref\n${x}\n%%EOF`);
 const a=document.createElement("a");a.href=URL.createObjectURL(new Blob(parca,{type:"application/pdf"}));a.download=ad+".pdf";document.body.append(a);a.click();a.remove();setTimeout(()=>URL.revokeObjectURL(a.href),4000)}
const mp=l=>l.map(x=>[x[0].replace(/^\S+ /,""),x[1].map(y=>"• "+y).join(" ")]);
const PDF=[
["Gunluk-Iletisim-Rehberi","Günlük İletişim Rehberi","💬",()=>[["Altın kural","Kişiye tercih ettiği iletişim yolunu sor."],["Dikkat çekme","Görüş alanında el salla veya omza hafifçe dokun."],["Konuşurken","Yüzün görünür ve aydınlık olsun. Ağzını kapatma, arkanı dönme, bağırma."],["Yazarken","Kısa ve açık cümle kur."],["Tercüman varken","Tercümana değil, sağır kişiye hitap et."],["Hazır cümleler",HAZIR.join(" • ")]]],
["Zorluklar-ve-Cozumler","Zorluklar ve Çözümler","🧗",()=>ZORLUK.map(x=>[x[1],x[2]+" Çözüm: "+x[3]])],
["Zor-Durum-Rehberi","Zor Durum Rehberi","🆘",()=>mp(ACIL)],
["Yanlis-Bilinenler","Yanlış Bilinenler ve Doğruları","💡",()=>MITLER.map(x=>["Yanlış: "+x[0],"Doğrusu: "+x[1]])],
["Engel-Rehberi","Engel Rehberi","♿",()=>mp(ENGEL)],
["Gunluk-Yasam-Senaryolari","Günlük Yaşam Senaryoları","🎭",()=>SENARYOLAR.map(s=>[s[0],s[2]+" Doğru yaklaşım: "+s[3][0]+" Kaçın: "+s[5]])],
["Mini-Test-Kitapcigi","Mini Test Kitapçığı","📝",()=>[...TEST.map((t,i)=>[(i+1)+". soru",t[0]+" Seçenekler: "+kar(t[1]).join(" / ")]),["Cevap anahtarı",TEST.map((t,i)=>(i+1)+") "+t[2]).join("; ")]]]
];
SAYFA.kutuphane=m=>{m.innerHTML=`<h2>Dijital Kütüphane</h2><p class="soft">PDF'ler tarayıcında oluşturulur.</p><div class="grid">${PDF.map((p,i)=>`<div class="card lift"><span class="big float">${p[2]}</span><h3>${p[1]}</h3><button data-p="${i}">⬇ PDF indir</button></div>`).join("")}</div><h2>Sözlük</h2><div class="card"><ul><li><a target="_blank" rel="noopener" href="${SOZLUK}">Güncel Türk İşaret Dili Sözlüğü (video)</a></li></ul></div>`;
$$("[data-p]").forEach(b=>b.onclick=()=>{const p=PDF[+b.dataset.p];pdfIndir(p[0],pdfBelge(p[1],p[3]()));bildir("PDF hazırlandı.")})};

const sart=()=>[["10 kelime öğren",S.ogr.length,10],["3 senaryo tamamla",S.sen.length,3],["2 farklı oyun bitir",Object.keys(S.oyun).length,2]];
SAYFA.panel=m=>{const oy=Object.values(S.oyun).reduce((a,b)=>a+b,0),bg=S.gun[bugun()]||0;
const gunler=[...Array(7)].map((_,i)=>{const d=new Date();d.setDate(d.getDate()-6+i);const k=d.getFullYear()+"-"+String(d.getMonth()+1).padStart(2,"0")+"-"+String(d.getDate()).padStart(2,"0");return[d.toLocaleDateString("tr-TR",{weekday:"short"}),S.gun[k]||0]});const mx=Math.max(50,...gunler.map(g=>g[1]));
const cubuk=(l,v,t)=>`<p>${l}: <b>${v}</b>/${t}</p><div class="progress" role="progressbar" aria-label="${l}" aria-valuemin="0" aria-valuemax="${t}" aria-valuenow="${Math.min(v,t)}"><i style="width:${Math.min(100,v/t*100)}%"></i></div>`;
const rozet=[["🌱","İlk Adım",S.ogr.length>=1],["📚","Kelime Avcısı",S.ogr.length>=10],["🎭","Köprü Kurucu",S.sen.length>=3],["🏅","Senaryo Ustası",S.sen.length>=8],["🎮","Oyun Sever",oy>=5],["⭐","100 Puan",S.puan>=100],["💎","500 Puan",S.puan>=500]];
const hazir=S.ad&&sart().every(s=>s[1]>=s[2]);
m.innerHTML=`<h2>${S.ad?E(S.ad)+" için gelişim paneli":"Kişisel Gelişim Paneli"}</h2><p class="soft">Veriler yalnızca bu tarayıcıda saklanır.</p><form id="af" class="card row" novalidate><label for="ad">Adın Soyadın</label><input id="ad" maxlength="40" value="${E(S.ad)}"><button>Kaydet</button><p id="hata" role="alert"></p></form>
<div class="grid">${[[S.ogr.length,"öğrenilen kelime"],[S.test,"tamamlanan test"],[S.puan,"toplam puan"],[S.sen.length,"tamamlanan senaryo"]].map((x,i)=>`<div class="cat c${i}"><span class="big">${x[0]}</span>${x[1]}</div>`).join("")}</div>
<div class="grid"><div class="card"><h3>Son 7 gün (puan)</h3><svg viewBox="0 0 280 150" width="100%" role="img" aria-label="${gunler.map(g=>g[0]+" "+g[1]).join(", ")}">${gunler.map((g,i)=>`<rect x="${i*40+8}" y="${125-g[1]/mx*105}" width="24" height="${g[1]/mx*105+2}" rx="6" fill="${["#7b52d9","#14b8a6","#ff6f61","#ff9f4a"][i%4]}"/><text x="${i*40+20}" y="143" text-anchor="middle" font-size="11" fill="currentColor">${g[0]}</text><text x="${i*40+20}" y="${118-g[1]/mx*105}" text-anchor="middle" font-size="10" fill="currentColor">${g[1]}</text>`).join("")}</svg></div>
<div class="card"><h3>Günlük hedef ve ilerleme</h3>${cubuk("Bugünkü puan",bg,50)}${cubuk("Öğrenilen kart",S.ogr.length,KELIMELER.length)}${cubuk("Senaryo",S.sen.length,8)}</div></div>
<h2>Rozetler</h2><div class="grid">${rozet.map(r=>`<div class="card badge ${r[2]?"":"off"}"><span class="big">${r[0]}</span><b>${r[1]}</b><p>${r[2]?"Kazanıldı":"Kilitli"}</p></div>`).join("")}</div>
<h2>Favori kelimeler</h2><div class="chips">${S.fav.map(f=>`<button class="ghost" data-git="${E(f)}">${E(f)}</button>`).join("")||"Henüz favori yok."}</div>
<h2>Başarı belgesi</h2><div class="card">${sart().map(s=>cubuk(s[0],Math.min(s[1],s[2]),s[2])).join("")}<p class="soft">Bu belge resmî bir eğitim sertifikası değildir.</p><button id="belge" ${hazir?"":"disabled"}>🎓 Belgemi PDF indir</button>${hazir?"":"<p>Belge için adını kaydet ve üç hedefi tamamla.</p>"}</div>
<p style="margin-top:1rem"><button id="sil" class="ghost">Verilerimi sıfırla</button></p>`;
$("#af").onsubmit=e=>{e.preventDefault();const v=$("#ad").value.trim();if(!/^[\p{L} .'-]{2,40}$/u.test(v)){$("#hata").textContent="Lütfen en az 2 harfli geçerli bir ad yaz.";return}S.ad=v;kaydet();yonlendir();bildir("Kaydedildi.")};
$("#belge").onclick=belge;$("#sil").onclick=()=>{if(confirm("Tüm ilerlemen silinsin mi?")){S=structuredClone(BOS);kaydet();yonlendir()}}};
function belge(){const c=document.createElement("canvas");c.width=1754;c.height=1240;const x=c.getContext("2d");x.fillStyle="#fffaf2";x.fillRect(0,0,1754,1240);
 ["#6d4bd0","#14b8a6","#ff6f61","#ffb067"].forEach((r,i)=>{x.strokeStyle=r;x.lineWidth=14;x.strokeRect(30+i*20,30+i*20,1694-i*40,1180-i*40)});x.textAlign="center";
 const yaz=(t,y,f,r)=>{x.font=f;x.fillStyle=r;x.fillText(t,877,y,1450)};yaz("SESLERİN ÖTESİNDE",230,"bold 40px Arial","#0f8f93");yaz("Başarı Belgesi",370,"bold 100px Georgia","#4b2aa8");yaz("Bu belge",470,"34px Arial","#5d5878");yaz(S.ad,590,"italic bold 80px Georgia","#c93f55");
 yaz("adlı katılımcının erişilebilir iletişim farkındalık etkinliklerini tamamladığını gösterir.",690,"32px Arial","#221d3d");yaz(`${S.ogr.length} kart · ${S.sen.length} senaryo · ${Object.keys(S.oyun).length} farklı oyun · ${S.puan} puan`,780,"bold 32px Arial","#4b2aa8");yaz("Tarih: "+new Date().toLocaleDateString("tr-TR"),900,"30px Arial","#221d3d");yaz("Her işaret bir anlam, her iletişim bir köprü.",1000,"italic 36px Georgia","#0f8f93");yaz("Resmî eğitim sertifikası değildir; işaret dili yeterliliği belgelemez.",1090,"24px Arial","#5d5878");pdfIndir("Basari-Belgesi",[c],true)}

SAYFA.hakkimizda=m=>{m.innerHTML=`<h2>Hakkımızda</h2><div class="grid"><div class="card"><h3>Neden bu proje?</h3><p>İşiten ve Sağır bireyler arasında daha bilinçli, saygılı bir iletişime katkı sunmak ve erişilebilirliğin herkesin sorumluluğu olduğunu hatırlatmak için.</p></div><div class="card"><span class="big">🌷</span><h3>Gülşah Sevil</h3><p>İstanbul Sabahattin Zaim Üniversitesi Sosyal Hizmet lisans öğrencisiyim. Türk İşaret Dili öğrenmeye devam ediyorum ve bu projeyi erişilebilir iletişime katkı sunmak amacıyla hazırladım.</p></div><div class="card"><h3>Doğruluk sözümüz</h3><p>Doğrulanmamış hiçbir el hareketini TİD işareti olarak göstermiyoruz; işaretler için kaynağa yönlendiriyoruz. Hata görürsen resmî sözlüğü esas al.</p></div></div>`};
const KAYNAK=[["BM Engelli Haklarına İlişkin Sözleşme (tam metin)","https://www.aile.gov.tr/eyhgm/engellilerin-haklarina-iliskin-sozlesme/sozlesme-surumleri-ve-ek-protokol/normal-surum/tam-metin/"],["UNICEF Türkiye, Çocuk Haklarına Dair Sözleşme","https://www.unicef.org/turkiye/cocuk-haklarina-dair-sozlesme"],["Aile ve Sosyal Hizmetler Bakanlığı, Güncel Türk İşaret Dili Sözlüğü",SOZLUK],["Bakanlık: TİD Sözlüğü hakkında","https://aile.gov.tr/btgmd/e-hizmetler-yeni/tid-sozluk"],["5378 sayılı Engelliler Hakkında Kanun","https://aile.gov.tr/eyhgm/mevzuat/ulusal-mevzuat/kanunlar/engelliler-hakkinda-kanun/"],["WHO, Deafness and hearing loss","https://www.who.int/news-room/fact-sheets/detail/deafness-and-hearing-loss"],["Bakanlık SSS: İşitme engellilerde acil sağlık hizmeti (ESİM)","https://aile.gov.tr/sss/engelli-ve-yasli-hizmetleri-genel-mudurlugu/saglik-hizmetleri/q-0006/"],["Karaca & Bayır (2018), Türk İşaret Dili İncelemesi","https://dergipark.org.tr/en/download/article-file/565148"],["İşitme yetersizliği olan bireylerin iletişim güçlükleri araştırması (DergiPark)","https://dergipark.org.tr/tr/download/article-file/3204772"],["Alsancak & Özkan (2024), Sağır Bireylerin Damgalanma Deneyimleri","https://dergipark.org.tr/tr/download/article-file/3485210"]];
SAYFA.kaynakca=m=>{m.innerHTML=`<h2>Kaynakça ve doğrulama</h2><div class="card"><ul>${KAYNAK.map(k=>`<li><a target="_blank" rel="noopener" href="${k[1]}">${k[0]}</a></li>`).join("")}</ul></div><div class="card" style="margin-top:1rem"><h3>Bilgi ve örnek ayrımı</h3><p>Yasa ve sayısal bilgiler yukarıdaki kaynaklara ve ilgili BM sözleşmelerine dayanır. Senaryolar kurgusal eğitim örnekleridir; iletişim önerileri genel rehberdir, kişinin tercihi önceliklidir.</p></div>`};

/* =====================================================
   5) YÖNLENDİRME VE OLAYLAR
   ===================================================== */
function yonlendir(){clearInterval(zam);$$("#buyuk").forEach(d=>d.remove());let r=location.hash.slice(1);if(!SAYFA[r])r="ana";const m=$("#icerik");m.style.animation="none";void m.offsetWidth;m.style.animation="";SAYFA[r](m);
 $("#nav").innerHTML=MENU.map(x=>`<a href="#${x[0]}" ${x[0]===r?'aria-current="page"':""}>${x[1]}</a>`).join("");$("#nav").classList.remove("open");$("#menuBtn").setAttribute("aria-expanded","false");document.title=MENU.find(x=>x[0]===r)[1]+" | Seslerin Ötesinde"}
window.addEventListener("hashchange",()=>{yonlendir();scrollTo(0,0)});
$("#menuBtn").onclick=e=>e.currentTarget.setAttribute("aria-expanded",$("#nav").classList.toggle("open"));
$("#a11yBtn").onclick=e=>e.currentTarget.setAttribute("aria-expanded",$("#a11y").classList.toggle("open"));
document.addEventListener("keydown",e=>{if(e.key==="Escape"){$("#a11y").classList.remove("open");$("#a11yBtn").setAttribute("aria-expanded","false")}});
$("#a11y").onclick=e=>{const a=e.target.dataset.a;if(!a)return;if(a==="theme")A.theme=A.theme==="dark"?"light":"dark";else if(a==="plus")A.size=Math.min(150,A.size+10);else if(a==="minus")A.size=Math.max(80,A.size-10);else if(a==="reset")A={theme:"light",hc:false,size:100,readable:false,calm:false};else A[a]=!A[a];ayarUygula()};
document.addEventListener("click",e=>{const t=e.target.closest("[data-fav],[data-ogr],[data-git],[data-kopya]");if(!t)return;const d=t.dataset;
 if(d.kopya!==undefined){if(navigator.clipboard)navigator.clipboard.writeText(d.kopya).then(()=>bildir("“"+d.kopya+"” kopyalandı; sözlükte arayabilirsin.")).catch(()=>{});return}
 if(d.git){ara=tam=d.git;filtre="Tümü";if(location.hash==="#akademi"){yonlendir();scrollTo(0,0)}else location.hash="akademi";return}
 const ad=d.fav||d.ogr,l=d.fav?S.fav:S.ogr,i=l.indexOf(ad);
 if(i>-1)l.splice(i,1);else{l.push(ad);if(d.ogr){const k="p_"+ad;if(!S[k]){S[k]=1;puan(5)}}}kaydet();
 const on=l.includes(ad);t.textContent=d.fav?(on?"★ Favoride":"☆ Favori"):(on?"✓ Öğrenildi":"Öğrendim");t.setAttribute("aria-pressed",on)});
if(/^https:\/\/github\.com\//.test(AYAR.github))$("#gh").innerHTML=`· <a href="${E(AYAR.github)}" target="_blank" rel="noopener">GitHub</a>`;
ayarUygula();yonlendir();
</script>
</body>
</html>
