# Form declaratie_instalare_RBC

# Requirements for creating exe file:
# Salvare corecta a pdf-ului si asezarea in pagina (09.2025)


- pyinstaller

- in PyCharm terminall run the following command to create exe file:

```
pyinstaller --onefile --noconsole --name declaratie_instalare_rbc.exe --add-data "templates;templates" --add-data "static;static" app.py

```
