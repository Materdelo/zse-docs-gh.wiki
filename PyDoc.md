## Narzędzie PyDoc
Link: [https://docs.python.org/3/library/pydoc.html](https://docs.python.org/3/library/pydoc.html)
### Instalacja
To narzędzie jest dostępne jako moduł do instalacji z managera pakietów `pip` przez twórców Python'a

`pip install pydoc`<br><br>
`python3 -m pip install pydoc`

### Użycie
Gdy moduł pydoc jest zarejestrowany jako aplikacja w systemie opercyjnym:

`pydoc -w MojaKlasa`<br><br>
`pydoc -w MojModul/MojaKlasa`

Gdy moduł nie jest rozpoznawalny jako aplikacja dostępna w systemie:

`python3 -m pydoc -w MojaKlasa`<br><br>
`python3 -m pydoc -w MojModul/MojaKlasa`

### Wynik
![Wynik pydoc](https://github.com/user-attachments/assets/72792a76-d989-4f69-9ff3-217fa157df1e)
