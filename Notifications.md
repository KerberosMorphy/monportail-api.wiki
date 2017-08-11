For all these routes, the base URL is `https://monportail.ulaval.ca`.

# `GET /communication/v1/messagesimportants`

This route returns all the important messages associated with a given user. 

## Input

Authentication is necessary.

## Parameters

This route has two parameters `idutilisateurmpo` and `statutpublication`. The first one is the given user ID. The second one is still unknown since it is always set to `PUBLIE` for all the requests I have seen. All these parameters must be URL encoded (i.e. `/communication/v1/messagesimportants?idutilisateurmpo=xxxxxxxx&statutpublication=PUBLIE`).

## Output

```json
{
    "idUtilisateurMpo": "6287333",
    "nombreTotalMessagesImportants": 1,
    "numeroPage": 0,
    "messagesImportants": [
        {
            "idMessageImportant": "235757",
            "idUtilisateurMpo": "6287333",
            "communication": {
                "codeCommunication": "MI-REG20",
                "codeGroupe": "INSCR_COURS",
                "codeCategorie": "ETUDES",
                "typeCommunication": "MESSAGE_IMPORTANT",
                "etiquettes": [],
                "visibleAuxUtilisateurs": true,
                "publiable": true
            },
            "infoCorrelationSource": {
                "codeSysteme": "SET",
                "typeDonneeSource": "inscriptions.StatutEtudiantSession",
                "idDonneeSource": "5074838-201709",
                "metadonnees": {
                    "horodateDebutInscription": "2017-04-10T06:00-04:00[America/New_York]"
                }
            },
            "horodatePublication": "2017-04-09T06:01:46-04:00[America/New_York]",
            "horodateArchivage": "2017-09-05T00:00:00-04:00[America/New_York]",
            "statutPublication": "PUBLIE",
            "courant": true,
            "objet": "Inscription aux cours - Automne 2017",
            "messageHtml": "Vous pourrez vous inscrire aux cours pour la session d'automne 2017 \u00e0 partir de demain le lundi 10 avril \u00e0&nbsp;6&nbsp;h.",
            "liensAction": [
                {
                    "nom": "Acc\u00e9der \u00e0 l'inscription aux cours",
                    "url": "https://audit.monportail.ulaval.ca/audit/v1/redirection?urldestination=https%3A%2F%2Fmonportail.ulaval.ca%2Fetudes%2Finscription%2F&codeLien=inscriptionCours&codeCommunication=MI-REG20&codeacces=JOSMI4&origine=messageImportant",
                    "externe": false
                }
            ],
            "parametres": {
                "anneeSession": 2017,
                "saisonSession": "AUTOMNE",
                "dateDebutPeriodeInscription": "2017-04-10T06:00:00-04:00[America/New_York]",
                "dateFinPeriodeInscription": "2017-09-04T23:59:59-04:00[America/New_York]",
                "nomsProgrammesIDP": [],
                "nomsProgrammesIWeb": [
                    "Baccalaur\u00e9at en g\u00e9nie logiciel"
                ],
                "etudiantInscritINPC": false,
                "type": "parametresDebutPeriodeInscriptionCours"
            },
            "supprime": false,
            "numeroChangement": 312414
        }
    ]
}
```