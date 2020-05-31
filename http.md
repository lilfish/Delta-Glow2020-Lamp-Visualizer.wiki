# HTTP Versturen

Om de lampen van kleur te laten wisselen moet je een JSON object sturen naar localhost + de poort die je in de settings.txt hebt gezet (default is :4444)

> http://localhost:4444 of http://127.0.0.1:4444

Het JSON formaat wat je moet sturen om de lamp te bedienen ziet er als volgt uit:

```json
{
    "lights": [
         {
            "id": "0",
            "value": "125,125,125,1"
        }, {
            "id": "1",
            "value": "125,125,125,1"
        }
    ]
}
```

Bij het voorbeeld hierboven zet je lamp 1 en 2 aan met een rgba waarden van ``"125,125,125,1"``

De volgorden van de lampen ziet er zo uit:

| Rij | Lampen |
| ------ | ------ |
| Buitenste | 0 - 18 |
| Middelste | 19 - 30 |
| Binnenste | 31 - 38 |


**Belangrijk!**
De visualizer houdt geen rekening met slechte JSON en geeft hierbij geen errors!

## Voorbeelden

Postman:

![image](uploads/7c50a0df942daa062df11f1f01d1a395/image.png)

Alle lampen rood:

```json
{
    "lights": [
        {
            "id": "0",
            "value": "255,0,0,1"
        },{
            "id": "1",
            "value": "255,0,0,1"
        },
        {
            "id": "2",
            "value": "255,0,0,1"
        },{
            "id": "3",
            "value": "255,0,0,1"
        },{
            "id": "4",
            "value": "255,0,0,1"
        },{
            "id": "5",
            "value": "255,0,0,1"
        },{
            "id": "6",
            "value": "255,0,0,1"
        },{
            "id": "7",
            "value": "255,0,0,1"
        },{
            "id": "8",
            "value": "255,0,0,1"
        },{
            "id": "9",
            "value": "255,0,0,1"
        },{
            "id": "10",
            "value": "255,0,0,1"
        },{
            "id": "11",
            "value": "255,0,0,1"
        },{
            "id": "12",
            "value": "255,0,0,1"
        },{
            "id": "13",
            "value": "255,0,0,1"
        },{
            "id": "14",
            "value": "255,0,0,1"
        },{
            "id": "15",
            "value": "255,0,0,1"
        },{
            "id": "16",
            "value": "255,0,0,1"
        },{
            "id": "17",
            "value": "255,0,0,1"
        },{
            "id": "18",
            "value": "255,0,0,1"
        },{
            "id": "19",
            "value": "255,0,0,1"
        },{
            "id": "20",
            "value": "255,0,0,1"
        },{
            "id": "21",
            "value": "255,0,0,1"
        },{
            "id": "22",
            "value": "255,0,0,1"
        },{
            "id": "23",
            "value": "255,0,0,1"
        },{
            "id": "24",
            "value": "255,0,0,1"
        },{
            "id": "25",
            "value": "255,0,0,1"
        },{
            "id": "26",
            "value": "255,0,0,1"
        },{
            "id": "27",
            "value": "255,0,0,1"
        },{
            "id": "28",
            "value": "255,0,0,1"
        },{
            "id": "29",
            "value": "255,0,0,1"
        },{
            "id": "30",
            "value": "255,0,0,1"
        },{
            "id": "31",
            "value": "255,0,0,1"
        },{
            "id": "32",
            "value": "255,0,0,1"
        },{
            "id": "33",
            "value": "255,0,0,1"
        },{
            "id": "34",
            "value": "255,0,0,1"
        },{
            "id": "35",
            "value": "255,0,0,1"
        },{
            "id": "36",
            "value": "255,0,0,1"
        },{
            "id": "37",
            "value": "255,0,0,1"
        },{
            "id": "38",
            "value": "255,0,0,1"
        }
    ]
}
```


