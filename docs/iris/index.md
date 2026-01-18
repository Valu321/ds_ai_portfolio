# 🌸 Iris Dataset: Czy klasyk może nas jeszcze czymś zaskoczyć?

**Utworzono: 05-03-2025**

<div class="project-intro">

<p>Zanim zaczniesz modelować, musisz zrozumieć swoje dane. To zasada, którą kierowałem się w tym projekcie. Wziąłem na warsztat najpopularniejszy zbiór w Data Science i zamiast bezrefleksyjnie trenować model, przeprowadziłem <strong>audyt jakości danych</strong>.</p>

</div>

## ✨ Co wyróżnia ten projekt?

<div class="project-highlights">

<div>

<h3>✅ Znalezienie błędów w "idealnych" danych</h3>

<p>Wykryłem duplikaty i niespójności, o których istnieniu rzadko się mówi w kursach. Nawet najbardziej znane zbiory danych wymagają weryfikacji!</p>

</div>

<div>

<h3>✅ Liczby, nie tylko obrazki</h3>

<p>Wizualizacje poparłem twardą statystyką (agregacje, odchylenia standardowe, testy statystyczne). Każda wizualizacja ma swoje uzasadnienie.</p>

</div>

<div>

<h3>✅ Wnioski biznesowe</h3>

<p>Pokazałem, które cechy rzeczywiście mają "siłę predykcyjną" (feature importance) jeszcze przed użyciem Machine Learningu.</p>

</div>

</div>

<div class="project-description">

<p>Zobacz, jak wygląda proces <strong>EDA (Exploratory Data Analysis)</strong>, w którym niczego nie przyjmuje się "na wiarę". Każdy krok analizy jest udokumentowany i uzasadniony.</p>

</div>

<div class="download-section">

<a href="iris.ipynb" class="md-button md-button--primary download-btn">📥 Pobierz Notebook Jupyter</a>

</div>

<div class="notebook-container">

<iframe
    id="content"
    src="iris.html"
    width="100%"
    title="Iris Dataset Analysis - Jupyter Notebook"
    loading="lazy"
></iframe>

</div>
<script>
function resizeIframeToFitContent(iframe) {
    iframe.style.height = (iframe.contentWindow.document.documentElement.scrollHeight + 50) + "px";
    iframe.contentDocument.body.style["overflow"] = 'hidden';
}
window.addEventListener('load', function() {
    var iframe = document.getElementById('content');
    resizeIframeToFitContent(iframe);
});
window.addEventListener('resize', function() {
    var iframe = document.getElementById('content');
    resizeIframeToFitContent(iframe);
});
</script>
