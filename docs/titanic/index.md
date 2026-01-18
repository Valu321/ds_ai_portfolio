# 🚢 Titanic Dataset: Co mówią liczby, gdy milkną instrumenty?

**Utworzono: 05-04-2025**

<div class="project-intro">

<p>Wszyscy znamy historię góry lodowej i "niezatapialnego" statku. Ale czy wiesz, że statystyka opowiada o tej nocy zupełnie inną historię? W tym projekcie nie tylko przewiduję, kto przeżył. Wchodzę w rolę detektywa, który w surowych danych szuka odpowiedzi na pytanie: <strong>co tak naprawdę decydowało o życiu i śmierci?</strong></p>

</div>

## ✨ Dlaczego warto zajrzeć do środka?

<div class="project-highlights">

<div>

<h3>🕵️‍♂️ Sherlock Holmes i brakujące dane</h3>

<p>Zbiór danych wygląda na kompletny? Nic bardziej mylnego. Namierzyłem aż <strong>91% brakujących informacji o odnalezionych ciałach</strong> i 77% braków w numerach kabin. W notebooku pokazuję, jak nie dać się zwieść pozorom i jak te luki wpływają na wiarygodność historycznych wniosków.</p>

</div>

<div>

<h3>💸 Czy pieniądze kupowały życie?</h3>

<p>Liczby nie kłamią: pasażerowie pierwszej klasy mieli <strong>aż 62% szans na przeżycie</strong>. Zderzyłem to z klasą trzecią, gdzie sytuacja wyglądała dramatycznie inaczej. Sprawdziłem też, czy wiek szedł w parze z bogactwem (spoiler: niekoniecznie!).</p>

</div>

<div>

<h3>👵 Klub 70+ i anomalie</h3>

<p>Na pokładzie były tylko <strong>4 osoby powyżej 70. roku życia</strong>. Wszyscy podróżowali pierwszą klasą. Czy to zagwarantowało im bezpieczeństwo? W analizie przyglądam się tym i innym wartościom odstającym (outliers), które mogą wywrócić każdy model ML do góry nogami.</p>

</div>

</div>

<div class="project-description">

<p>To nie jest tylko suchy kod. To podróż przez <strong>EDA (Exploratory Data Analysis)</strong>, inżynierię cech i czyszczenie danych, która kończy się konkretnymi, czasem zaskakującymi wnioskami.</p>

</div>

<div class="download-section">

<a href="titanic.ipynb" class="md-button md-button--primary download-btn">📥 Pobierz Notebook i sprawdź kod</a>

</div>

<div class="notebook-container">

<iframe
    id="content"
    src="titanic.html"
    width="100%"
    title="Titanic Dataset Analysis - Jupyter Notebook"
    loading="lazy"
></iframe>

</div>
<script>
function resizeIframeToFitContent(iframe) {
    iframe.style.height = (iframe.contentWindow.document.documentElement.scrollHeight + 50) + "px";
    iframe.contentDocument.body.style["overflow"] = 'hidden';
}
</script>