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
![Wynik PyDoc](https://cdn.discordapp.com/attachments/1034029157065171026/1342934039925100594/image.png?ex=67bb7049&is=67ba1ec9&hm=d34d2b503cd92743b8b5f87f29a14fb008e6b211f23e3ebc180dda2f84db4d64&)