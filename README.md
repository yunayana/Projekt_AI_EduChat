# Projekt AI EduChat

Flutterowa aplikacja do interaktywnej nauki z wykorzystaniem AI.  
Pozwala wgrywać PDF-y lub notatki, rozmawiać z własnymi materiałami, generować fiszki i quizy oraz ćwiczyć z pytaniami zadawanymi przez model. 

---

## Funkcje

- Wgrywanie materiałów (PDF / notatki tekstowe) i ich indeksowanie pod kątem pytań. 
- Chat z własnymi materiałami – model odpowiada wyłącznie na podstawie załadowanych treści.
- Generowanie:
  - fiszek do nauki,
  - quizów jednokrotnego / wielokrotnego wyboru,
  - pytań otwartych do powtórek.
- Tryb „AI EduChat” – aplikacja zadaje pytania do materiału, a użytkownik odpowiada.
- Strumieniowanie odpowiedzi (SSE streaming) dla płynnego wyświetlania tekstu. 
- Integracja z lokalnymi/serwerowymi modelami LLM przez Ollama API.

---

## Stos technologiczny

- **Flutter** – aplikacja mobilna / desktopowa.
- **Clean Architecture** – podział na warstwy: presentation, application, domain, data.
- **flutter_bloc** – zarządzanie stanem i logiką ekranów.
- **SSE (Server-Sent Events)** – streaming odpowiedzi modelu.
- **Ollama APIs** – backend LLM (lokalny lub w chmurze) do generowania odpowiedzi i pytań. 

---

## Wymagania wstępne

- Flutter SDK (stabilna wersja 3.x lub wyższa).
- Zainstalowany i skonfigurowany **Ollama** (lokalnie lub zdalnie).
- Model(e) LLM pobrane w Ollama (np. `llama3`, `mistral`, itp.). 

---

## Przykładowy przepływ użytkownika

1. Użytkownik dodaje plik PDF lub notatki.
2. Aplikacja przetwarza dokument, wysyła fragmenty do modelu i tworzy wewnętrzną reprezentację wiedzy.
3. Użytkownik:
   - zadaje pytania, otrzymując odpowiedzi oparte na treści dokumentu,
   - generuje fiszki i quizy,
   - włącza tryb „AI EduChat”, w którym model zadaje mu pytania.

---


## Kontakt

Autor: **Valeriia Khylchenko    Yana Trotsenko**  

