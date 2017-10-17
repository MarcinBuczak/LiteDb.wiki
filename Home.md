LiteDB jest bazą wzorowaną na MongoDB, nadaje się idealnie do przechowywania danych na lokalnym komputerze z szybkim do nich dostępem.

LiteDB jest napisana w .NET 3.5 C# i instalujemy ją z NuGeta: 'Install-Package LiteDB' bądź dołączając DLL do projektu.
Co ważne licencja LiteDB jest bezpłatna dla wszystkich użytkowników. Więcej szczegółów na oficjalnej stronie: http://www.litedb.org/ .


Projekt przedstawia model danych składający się z  klasy Użytkownik która zawiera jego podstawowe dane zgrupowane w trzech klasach: Osoba, Adres, Uprawnienia. Zostały zaimplementowane podstawowe  metody służące  do operacji na danych( zapis/odczyt/edycja/usuwanie).

