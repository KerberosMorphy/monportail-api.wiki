The base URL of these routes is https://monportail.ulaval.ca.

# `GET /communication/v1/boitescourriels/:userid`

## Input

Authentication is necessary.

## Parameters

No parameters.

## Output

```json
{
    "idUtilisateurMpo": "6253333",
    "nombreCourrielsNonLus": 0,
    "pleine": false
}
```

# `GET /communication/v1/boitescourriels/:userid/apercuscourriel`

## Input

Authentication is necessary.

## Parameters

This route takes four parameters. The parameter `lu` is a boolean that indicates if the response includes the emails that have already been read. The parameter `nombrecaracteres` seems to be the number of characters to display. The parameter `numeropage` seems to be the page number to display. The parameter `taillepage` seems to be the page size. All the parameters must be URL encoded (i.e. `/communication/v1/boitescourriels/6253333/apercuscourriel?lu=false&nombrecaracteres=500&numeropage=0&taillepage=20`).

## Output

```json
{
    "idUtilisateurMpo": "6253333",
    "nombreCourrielsTotal": 1,
    "numeroPage": 0,
    "apercusCourriel": [
        "idCourriel": "BADdBFY0F2E1ZmViLTkzOGEtNDQwN…Vo2XRqs+/iQ2sahxABF+ZYGfABA=",
        "dateReception": "2017-07-03T11:57:05-04:00[America/New_York]",
        "expediteur": {
            "nom": "L'abonne BUS Etudiant",
            "adresse": "noreply@rtcquebec.ca"
        },
        "nom": "L'abonne BUS Etudiant",
        "adresse": "noreply@rtcquebec.ca",
        "sujet": "C'est maintenant le temps de s'abonner!",
        "apercuTexte": "[http://www.rtcquebec.ca/Portals/0/Admin/AbonneBUS/Banniere_haut_etudiant_2.png]Période d'abonnement à L'abonne BUS Étudiant : c'est commencé!Bonjour,La période d’inscription à L’abonne BUS Étudiant est en cours pour la session d’automne ou les sessions automne-hiver.Les plus de L'abonne BUS Étudiant :  *   Rabais de 10 % sur les abonnements mensuels.  *   Paiement automatisé à tous les mois - un casse-tête en moins!  *   Contrat d'abonnement du RTC enregistré directeme",
        "lu": false
    ]
}
```