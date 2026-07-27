# Brutto-Netto Gehaltsrechner（税前税后薪资计算器）

这是一个 Node.js 程序，用于从 https://www.brutto-netto-rechner.info/ 获取一个薪资范围的数据。示例请参阅 [EXAMPLE.md](EXAMPLE.md)。

调用 ```index.js``` 时，程序将生成一个 CSV 文件。

若要更改薪资范围，需要修改 ```index.js``` 中的：

``` Javascript
const bereich = [30000, 120000];
```

若要调整其他表单值（实物福利、年龄、联邦州等），需要修改表单数据：

``` json
    form: {
        "f_bruttolohn": bJahr,
        "f_abrechnungszeitraum": "jahr",
        "f_geld_werter_vorteil": 0,
        "f_abrechnungsjahr": 2018,
        "f_steuerfreibetrag": 0,
        "f_steuerklasse": 1,
        "f_kirche": "nein",
        "f_bundesland": "nordrhein-westfalen",
        "f_alter": 20,
        "f_kinder": "nein",
        "f_kinderfreibetrag": 0,
        "f_krankenversicherung": "pflichtversichert",
        "f_private_kv": "",
        "f_arbeitgeberzuschuss_pkv": "ja",
        "f_KVZ": 1.1,
        "f_rentenversicherung": "pflichtversichert",
        "f_arbeitslosenversicherung": "pflichtversichert",
        "ok": 1
    }
```
