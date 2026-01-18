# Analiza Ważności Cech (AutoML & AI)

<div class="hero-section" markdown="1">

**Od surowych danych do decyzji biznesowych w 3 minuty**

Zbudowałem kompleksowe narzędzie typu SaaS, które automatyzuje proces Machine Learningu. Aplikacja samodzielnie czyści dane, dobiera model (Regresja/Klasyfikacja), identyfikuje kluczowe czynniki wpływające na wynik, a następnie generuje raport biznesowy przy użyciu GPT-4o-mini.

</div>

---

## 💡 Geneza Projektu

W pracy Data Scientista często spotykam się z pytaniem: *"Co najbardziej wpływa na sprzedaż/odejścia klientów/wyniki?"*. Ręczne budowanie modelu za każdym razem jest czasochłonne.

Stworzyłem to narzędzie, aby:

1.  **Zdemokratyzować ML:** Pozwolić osobom nietechnicznym na szybką weryfikację hipotez.
2.  **Rozwiązać problem "Black Box":** Połączyć twarde metryki (Feature Importance) z opisem zrozumiałym dla biznesu (LLM).
3.  **Przetestować architekturę Cloud-Native:** Wdrożenie na DigitalOcean z wykorzystaniem Dockera i CI/CD.

---

## 🛠️ Architektura i Wyzwania Techniczne

Projekt to nie tylko wrapper na bibliotekę ML. To pełnoprawna aplikacja inżynierska rozwiązująca realne problemy infrastrukturalne.

<div class="approach-grid">

<div class="approach-item">
<h3>🧠 Smart Preprocessing & Safety Guard</h3>
<p>Dane użytkowników są "brudne". Zaimplementowałem autorską logikę w <code>AnalysisService</code>, która:</p>
<ul>
    <li>Automatycznie wykrywa i konwertuje formaty czasu (np. "MM:SS") na sekundy.</li>
    <li><strong>Safety Guard:</strong> Chroni przed błędami AutoML. Jeśli wykryje, że problem klasyfikacji ma zbyt wiele unikalnych klas (np. ranking), automatycznie przełącza się na regresję, ratując proces przed awarią.</li>
</ul>
</div>

<div class="approach-item">
<h3>🛡️ Memory Guard (Ochrona przed OOM)</h3>
<p>PyCaret jest pamięciożerny. Na tanich instancjach chmurowych (512MB/1GB RAM) groziło to zabiciem procesu przez <code>OOM Killer</code>.</p>
<p><strong>Rozwiązanie:</strong> Napisałem klasę <code>MemoryMonitor</code> działającą na osobnym wątku, która w czasie rzeczywistym śledzi zużycie RAM przez bibliotekę <code>psutil</code> i ostrzega użytkownika przed krytycznym zużyciem zasobów.</p>
</div>

<div class="approach-item">
<h3>🤖 Integracja z LLM (OpenAI + Langfuse)</h3>
<p>Wykres słupkowy to za mało dla biznesu. Aplikacja przesyła wyliczone wagi cech do <strong>GPT-4o-mini</strong>, który generuje narracyjny raport.</p>
<p>Całość jest monitorowana przez <strong>Langfuse</strong>, co pozwala mi śledzić jakość generowanych odpowiedzi oraz metryki użycia w środowisku produkcyjnym.</p>
</div>

</div>

---

## 🚀 Wdrożenie (CI/CD)

Aplikacja działa w modelu **Infrastructure as Code** na platformie DigitalOcean App Platform.

* **Docker:** Obraz oparty na `python:3.10-slim`. Kluczowym elementem było dodanie biblioteki systemowej `libgomp1`, wymaganej przez silnik LightGBM.
* **Konfiguracja:** Zdefiniowana w pliku `app.yaml`, z obsługą sekretów (API Keys) wstrzykiwanych na poziomie platformy.
* **Health Checks:** Skonfigurowany endpoint `/health` z interwałem 60s, zapobiegający błędnym restartom podczas długiego ładowania modelu.

---

<div class="cta-section" markdown="1">
### 🔴 Live Demo & Kod

Nie musisz wierzyć mi na słowo – sprawdź to sam. Aplikacja jest wdrożona w chmurze i gotowa do działania. Kliknij poniżej, aby przetestować ją na własnych danych lub przykładowym datasecie.

[🚀 Uruchom Aplikację (Live Demo)](https://most-important-variables-finder-puy87.ondigitalocean.app/){ .md-button .md-button--primary }
[💻 Zobacz kod na GitHub](https://github.com/Valu321/Most_important_variables_finder){ .md-button }
</div>