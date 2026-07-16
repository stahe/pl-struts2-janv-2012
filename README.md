# Wprowadzenie do frameworka Struts 2 na podstawie przykładów (2012)

🔗 **Kurs online:**
[https://stahe.github.io/pl-struts2-janv-2012/](https://stahe.github.io/pl-struts2-janv-2012/)

---

## Przegląd

Niniejszy dokument stanowi **wprowadzenie do frameworka Struts 2** oparte na podejściu krok po kroku z wykorzystaniem przykładów.

Struts 2 to framework internetowy w języku Java, który oferuje:

* zestaw bibliotek dystrybuowanych w postaci plików **JAR**
* framework programistyczny zapewniający strukturę podczas projektowania aplikacji internetowej

Celem jest zrozumienie podstawowych pojęć związanych ze Struts 2 w praktyce.

---

## Wymagania

Aby móc śledzić przykłady, wymagane są:

* podstawowa znajomość języka **Java**
* podstawowa znajomość **tworzenia aplikacji internetowych**, w szczególności **HTML**

Dodatkowe materiały są dostępne pod adresem:

* [http://developpez.com](http://developpez.com)

---

## Materiały do dalszego zgłębiania tematu

Więcej informacji:

* **[ref1]** Oficjalna dokumentacja Struts 2 (oficjalna strona projektu)
* **[ref2]** *Struts 2 in Action*
  Donald Brown – Chad Michael Davis – Scott Stanlick
  Manning Publishing

W niniejszym dokumencie od czasu do czasu pojawiają się odniesienia do książki *Struts 2 in Action* w celu dokładniejszego wyjaśnienia niektórych aspektów technicznych.

---

## Cel dydaktyczny

Dokument został opracowany w taki sposób, aby można go było czytać bez korzystania z komputera.
Zawiera liczne zrzuty ekranu ułatwiające zrozumienie treści.

---

## Rola Struts 2 w aplikacji internetowej

Struts 2 występuje **wyłącznie w warstwie internetowej** typowej architektury wielowarstwowej.

### Ogólna architektura

Klasyczna aplikacja internetowa może mieć następującą strukturę:

### 1️⃣ Warstwa internetowa

* Interfejs użytkownika (przeglądarka)
* Przetwarzanie żądań HTTP
* Generowanie odpowiedzi
* **Struts 2 znajduje się wyłącznie w tej warstwie**

### 2️⃣ Warstwa biznesowa

* Realizuje reguły biznesowe
* Przykład: obliczanie wynagrodzenia, generowanie faktury
* Wykorzystuje:

  * dane z warstwy internetowej
  * dane z bazy danych za pośrednictwem warstwy DAO

### 3️⃣ Warstwa DAO/JPA/JDBC

* Zarządzanie dostępem do danych
* DAO: obiekty dostępu do danych (Data Access Objects)
* JPA: Java Persistence API
* JDBC: dostęp do bazy danych na niskim poziomie
* JPA pełni funkcję ORM (Object Relational Mapper)

### 4️⃣ Integracja warstw

Może być zapewniona przez:

* **Spring**
* **EJB3 (Enterprise Java Bean)**

---

## Struktura przykładów

Większość przykładów w niniejszym dokumencie **wykorzystuje wyłącznie warstwę internetową**, aby położyć nacisk na Struts 2.

Na końcu dokumentu zbudowana zostanie **kompletna, wielowarstwowa aplikacja internetowa**:

* Warstwa internetowa
* Warstwa biznesowa
* Warstwa DAO
* Warstwa JPA/Hibernate
* Dostęp do bazy danych za pośrednictwem JDBC

Warstwy biznesowa i trwałości są dostarczane w postaci archiwum JAR, dzięki czemu czytelnik może skupić się przede wszystkim na warstwie internetowej.

---

## Grupa docelowa

* Programiści Java, którzy chcą zapoznać się ze Struts 2
* Studenci kierunków związanych z tworzeniem aplikacji internetowych w Javie
* Każdy, kto chce zrozumieć integrację Struts 2 z architekturą wielowarstwową

---

## Autor

Serge Tahé, wersja 2012

---
