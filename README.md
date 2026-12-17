# Animacje postaci humanoidalnych — projekt inżynierski

System projektowania i integracji animacji postaci humanoidalnych w **Unreal Engine**, zrealizowany jako projekt inżynierski na Politechnice Świętokrzyskiej.

### Zakres projektu

- Samodzielnie utworzyłam **28 animacji postaci**, m.in.: idle, chodzenie, bieganie, skoki (start, pętla, lądowanie), uderzenia lewą i prawą ręką, reakcję na trafienie oraz śmierć.
- Animacje przygotowałam w **dwóch stylach ruchu** oraz w wariantach **FK i IK**, co pozwala porównać charakter ruchu i sposób sterowania kończynami.
- Workflow obejmował tworzenie animacji w **Blenderze**, eksport do formatu **FBX** oraz integrację sekwencji w Unreal Engine.
- Projekt zawiera przygotowane assety postaci i mapy testowe do podglądu animacji w czasie rzeczywistym.

### Technologie

Unreal Engine, Blender, FBX, animacja postaci (FK/IK), integracja assetów 3D.

### Co pokazuje ten projekt

Umiejętność prowadzenia kompletnego pipeline'u animacji: od riggingu i animowania, przez eksport, po wdrożenie w silniku gry i weryfikację w aplikacji interaktywnej.

### Jak pobrać i otworzyć

Projekt waży około 1,5 GB, więc pobieranie może potrwać. 
```bash
git clone https://github.com/anusieqq/Animacje_Postaci.git
cd Animacje_Postaci
```

Wymagany **Unreal Engine 5.4**. Otwórz plik `Projekt_Animacji3d.uproject` (podwójne kliknięcie lub przez Epic Games Launcher) i poczekaj na pierwsze wczytanie assetów.
