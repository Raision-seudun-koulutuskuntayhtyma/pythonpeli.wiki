# Peliohjelmointia Pythonilla

## Aloitus ja asennus

1. Tee uusi repository GitHubiin
   - nimeksi esim "pythonpeli"
   - Valitse .gitignorelle Python
2. Kloonaa projekti GitHub Desktop'iin valitsemalla luodun projektin sivulta Code -> GitHub Desktop
3. Avaa projekti GitHub Desktopista Visual Studio Codella
4. Luo tiedosto nimeltään `main.py`, jotta VS Code ymmärtää kyseessä olevan Python-projekti
5. Luo venv
6. Aktivoi venv
7. Asenna pygame:
   ```sh
   pip install pygame
   ```
8. Varmista, että pygame toimii
   ```
   python -m pygame.examples.aliens
   ```

## Pelin perusrunko

Lisää `main.py`-tiedostoon pelin perusrunko:

```python
import pygame


def main():
    peli = Peli()
    peli.aja()


class Peli:
    def __init__(self):
        self.ajossa = True
 
    def aja(self):
        self.alustus()
        while self.ajossa:
            for event in pygame.event.get():
                self.tapahtuma(event)
            self.pelilogiikka()
            self.renderointi()
        self.lopetus()

    def alustus(self):
        pygame.init()
 
    def tapahtuma(self, event):
        pass

    def pelilogiikka(self):
        pass

    def renderointi(self):
        pass

    def lopetus(self):
        pygame.quit()
 

if __name__ == "__main__" :
    main()
```

# Kuvan lataus ja pyöritys
```python
import pygame

TAUSTAVARI = (180, 180, 240)  # (Red, Green, Blue), 0...255


def main():
    peli = Peli()
    peli.aja()


class Peli:
    def __init__(self):
        self.ajossa = True
        self.naytto = None
        self.leveys = 800
        self.korkeus = 600
        self.nayton_koko = (self.leveys, self.korkeus)
 
    def aja(self):
        self.alustus()
        while self.ajossa:
            for event in pygame.event.get():
                self.tapahtuma(event)
            self.pelilogiikka()
            self.renderointi()
        self.lopetus()

    def alustus(self):
        pygame.init()
        self.kello = pygame.time.Clock()
        self.naytto = pygame.display.set_mode(
            self.nayton_koko, pygame.HWSURFACE | pygame.DOUBLEBUF)
        self.kuva_iso = pygame.image.load("rocket_883.png")
        self.kuva_pieni = pygame.transform.rotozoom(self.kuva_iso, 0, 0.25)
        self.kulma = 0

    def tapahtuma(self, event):
        if event.type == pygame.QUIT:
            self.ajossa = False

    def pelilogiikka(self):
        self.kulma -= 3

    def renderointi(self):
        self.naytto.fill(TAUSTAVARI)  # (Red, Green, Blue)
        kuva = pygame.transform.rotozoom(self.kuva_pieni, self.kulma, 1)
        laatikko = kuva.get_rect(center=(400, 300))
        self.naytto.blit(kuva, laatikko.topleft)
        pygame.display.flip()
        self.kello.tick(60)  # 60 fps (frames per second)

    def lopetus(self):
        pygame.quit()
 

if __name__ == "__main__" :
    main()
```


## Liikutus hiiren sijainnin mukaan

Lisää `alustus`-metodin loppuun:
```python
        self.sijainti = (400, 300)
        self.nappi_pohjassa = False
```

Ja tapahtuma-metodiin:

```python
    def tapahtuma(self, event):
        if event.type == pygame.QUIT:
            self.ajossa = False
        elif event.type == pygame.MOUSEBUTTONDOWN:
            self.nappi_pohjassa = True
        elif event.type == pygame.MOUSEBUTTONUP:
            self.nappi_pohjassa = False
```

Pelilogiikkaan:
```python
    def pelilogiikka(self):
        if self.nappi_pohjassa:
            self.sijainti = pygame.mouse.get_pos()
        self.kulma = (self.kulma - 3) % 360
```

Renderöinnissä sijainti lasketaan `self.sijainti`-muuttujasta:
```python
        laatikko = kuva.get_rect(center=self.sijainti)
```
