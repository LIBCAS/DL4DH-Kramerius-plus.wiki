# Changelog

## v1.4.0
- úlohy obohacovania rozdelené na menšie, samostatné podúlohy
- implementované API pre prácu s jednotlivými podúlohami
- oprava nesprávne pomenovanýchch ActiveMQ front
- implementované server-side stránkovanie
- UI: implementovaný komplexnejší detail publikácie obsahujúci jednotlivé podúlohy
- UI: implementovaná možnosť prekliku z detailu publikácie na detail úlohy
- UI: implementovaná možnosť prekliku z detailu úlohy na detail publikácie
- pridané východzie radenie entít podľa dátumu vytvorenia
- pridaný atribút stavu posledného spustenia úlohy

## v1.3.0
- napojenie na register kramériov pre vystavenie informácií o používanom krameriovi
- opravené /api/info/kramerius API o pripojenom krameriovy
- pridané /api/info/version API pre informáciu o aktuálnej verzii a čase buildu
- pridaná validácia užívateľského vstupu pri obohacovaní

## v1.2.0
- implementácia abstrakcie nad Spring Batch
- implementácia DTO objektov
- implementácia mapovania DTO <-> entity
- implementácia generickej business vrstvy pre prácu s úlohami
- úprava API pre prácu s DTO

## v1.1.0
- Implementácia pokročilého schedulera (ActiveMQ + Spring Batch)
- pridané verzovanie
- integrácia spring batch
- implementácia spring úloh pre obohatenie
- implementácia spring úloh pre exportovanie
- integrácia JMS