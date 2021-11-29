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

