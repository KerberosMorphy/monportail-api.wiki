For all these routes, the base URL is https://monportail.ulaval.ca

# `GET /communication/v1/calendriers/operationnel`

This route returns some useful information about the user's calendar such as the calendar's ID. 

## Input

Authentication is necessary.

## Parameters

This route receives one parameter: `idutilisateurmpo`. This parameter is the user's ID. This parameter must be URL encoded (i.e. `/communication/v1/calendriers/operationnel?idutilisateurmpo=6287333`).

## Output

```json
{
    "idCalendrier": "689696",
    "idUtilisateurMpo": "6287333",
    "type": "PERSONNEL_OPERATIONNEL",
    "nom": "Calendrier universitaire",
    "idUtilisateurMpoProprietaire": "6253333",
    "metadonnees": {},
    "niveauAccesEffectif": "CONSULTATION",
    "numeroChangement": 117137
}
```

# `GET /communication/v1/calendriers/evenements.v2`

This route returns all the events between two dates in a given calendar.

## Input

Authentication is necessary.

## Parameters

This route receives four parameters. The parameter `horodatedebut` is the starting date of the events and the parameter `horodatefin` is the ending date. The parameter `idcalendrier` is the ID of the given calendar and `idutilisateurmpo` is the ID of the user. The parameters must be URL encoded (`communication/v1/calendriers/evenements.v2?horodatedebut=2017-06-25T04:00:00.000Z&horodatefin=2017-07-02T04:00:00.000Z&idcalendrier=79654&idutilisateurmpo=6253333`).

## Output

```json
{
    "evenements": [
        {
            "idEvenementCalendrier": "1987349",
            "idUtilisateurMpo": "6253333",
            "idCalendrier": "79654",
            "communication": {
                "codeCommunication": "E-FIN_DP_INSCR_COURS",
                "codeGroupe": "INSCR_COURS",
                "codeCategorie": "ETUDES",
                "typeCommunication": "EVENEMENT",
                "etiquettes": [],
                "visibleAuxUtilisateurs": true,
                "publiable": true
            },
            "etiquettes": [],
            "horodateDebut": "2017-06-30T00:00:00-04:00[America/New_York]",
            "horodateFin": "2017-07-01T00:00:00-04:00[America/New_York]",
            "touteLaJournee": true,
            "objet": "Fin de la p\u00e9riode d'inscription \u00e0 la session \u00e9t\u00e9 2017 \u2013 deuxi\u00e8me p\u00e9riode (juillet-ao\u00fbt) pour les cours de l'enseignement r\u00e9gulier",
            "metadonnees": {
                "codeSession": "201705"
            },
            "niveauAccesEffectif": "CONSULTATION",
            "numeroChangement": 2210110
        },
        {
            "idEvenementCalendrier": "1987363",
            "idUtilisateurMpo": "6253333",
            "idCalendrier": "79654",
            "communication": {
                "codeCommunication": "E-FERIE_FETE_CA",
                "codeGroupe": "CONGE",
                "codeCategorie": "AUTRES",
                "typeCommunication": "EVENEMENT",
                "etiquettes": [],
                "visibleAuxUtilisateurs": true,
                "publiable": true
            },
            "etiquettes": [],
            "horodateDebut": "2017-06-30T00:00:00-04:00[America/New_York]",
            "horodateFin": "2017-07-01T00:00:00-04:00[America/New_York]",
            "touteLaJournee": true,
            "objet": "F\u00eate du Canada",
            "metadonnees": {},
            "niveauAccesEffectif": "CONSULTATION",
            "numeroChangement": 2210124
        }
    ]
}
```

```json
{
    "evenements": [
        {
            "idEvenementCalendrier": "1987330",
            "idUtilisateurMpo": "6253333",
            "idCalendrier": "79654",
            "communication": {
                "codeCommunication": "E-FIN_DP_SESSN_ETE_REG",
                "codeGroupe": "AUTRES",
                "codeCategorie": "AUTRES",
                "typeCommunication": "EVENEMENT",
                "etiquettes": [],
                "visibleAuxUtilisateurs": true,
                "publiable": true
            },
            "etiquettes": [],
            "horodateDebut": "2017-08-11T00:00:00-04:00[America/New_York]",
            "horodateFin": "2017-08-12T00:00:00-04:00[America/New_York]",
            "touteLaJournee": true,
            "objet": "Fin de la deuxi195168me p195169riode de la session du0027195169t195169 2017 pour les cours de lu0027enseignement r195169gulier",
            "metadonnees": {
                "codeSession": "201705"
            },
            "niveauAccesEffectif": "CONSULTATION",
            "numeroChangement": 2210091
        },
        {
            "idEvenementCalendrier": "1987331",
            "idUtilisateurMpo": "6253333",
            "idCalendrier": "79654",
            "communication": {
                "codeCommunication": "E-FIN_DP_SESSN_ETE_LANG",
                "codeGroupe": "AUTRES",
                "codeCategorie": "AUTRES",
                "typeCommunication": "EVENEMENT",
                "etiquettes": [],
                "visibleAuxUtilisateurs": true,
                "publiable": true
            },
            "etiquettes": [],
            "horodateDebut": "2017-08-18T00:00:00-04:00[America/New_York]",
            "horodateFin": "2017-08-19T00:00:00-04:00[America/New_York]",
            "touteLaJournee": true,
            "objet": "Fin de la deuxi195168me p195169riode de la session du0027195169t195169 2017 pour les cours de lu0027195137cole de langues de la Facult195169 des lettres",
            "metadonnees": {
                "codeSession": "201705"
            },
            "niveauAccesEffectif": "CONSULTATION",
            "numeroChangement": 2210092
        },
        {
            "idEvenementCalendrier": "3263305",
            "idUtilisateurMpo": "6253333",
            "idCalendrier": "79654",
            "communication": {
                "codeCommunication": "E-FIN_INSCR_COURS",
                "codeGroupe": "INSCR_COURS",
                "codeCategorie": "ETUDES",
                "typeCommunication": "EVENEMENT",
                "etiquettes": [],
                "visibleAuxUtilisateurs": true,
                "publiable": true
            },
            "etiquettes": [],
            "horodateDebut": "2017-09-01T00:00:00-04:00[America/New_York]",
            "horodateFin": "2017-09-02T00:00:00-04:00[America/New_York]",
            "touteLaJournee": true,
            "objet": "Fin de la p195169riode du0027inscription 195160 la session du0027automne 2017 (enseignement r195169gulier)",
            "metadonnees": {
                "codeSession": "201709"
            },
            "niveauAccesEffectif": "CONSULTATION",
            "numeroChangement": 5990005
        },
        {
            "idEvenementCalendrier": "3263323",
            "idUtilisateurMpo": "6253333",
            "idCalendrier": "79654",
            "communication": {
                "codeCommunication": "E-FERIE_TRAVAIL",
                "codeGroupe": "CONGE",
                "codeCategorie": "AUTRES",
                "typeCommunication": "EVENEMENT",
                "etiquettes": [],
                "visibleAuxUtilisateurs": true,
                "publiable": true
            },
            "etiquettes": [],
            "horodateDebut": "2017-09-04T00:00:00-04:00[America/New_York]",
            "horodateFin": "2017-09-05T00:00:00-04:00[America/New_York]",
            "touteLaJournee": true,
            "objet": "F195170te du travail",
            "metadonnees": {},
            "niveauAccesEffectif": "CONSULTATION",
            "numeroChangement": 5990023
        },
        {
            "idEvenementCalendrier": "3750732",
            "idUtilisateurMpo": "6253333",
            "idCalendrier": "79654",
            "communication": {
                "codeCommunication": "E-DEBUT_SESSN",
                "codeGroupe": "AUTRES",
                "codeCategorie": "AUTRES",
                "typeCommunication": "EVENEMENT",
                "etiquettes": [],
                "visibleAuxUtilisateurs": true,
                "publiable": true
            },
            "etiquettes": [],
            "horodateDebut": "2017-09-04T00:00:00-04:00[America/New_York]",
            "horodateFin": "2017-09-05T00:00:00-04:00[America/New_York]",
            "touteLaJournee": true,
            "objet": "D195169but de la session du0027automne 2017 - du 4 septembre au 15 d195169cembre (15 semaines)",
            "metadonnees": {
                "codeSession": "201709"
            },
            "niveauAccesEffectif": "CONSULTATION",
            "numeroChangement": 6612433
        },
        {
            "idEvenementCalendrier": "3263306",
            "idUtilisateurMpo": "6253333",
            "idCalendrier": "79654",
            "communication": {
                "codeCommunication": "E-DEBUT_MODIF_COURS",
                "codeGroupe": "INSCR_COURS",
                "codeCategorie": "ETUDES",
                "typeCommunication": "EVENEMENT",
                "etiquettes": [],
                "visibleAuxUtilisateurs": true,
                "publiable": true
            },
            "etiquettes": [],
            "horodateDebut": "2017-09-05T00:00:00-04:00[America/New_York]",
            "horodateFin": "2017-09-06T00:00:00-04:00[America/New_York]",
            "touteLaJournee": true,
            "objet": "D195169but de la p195169riode de modification du choix de cours",
            "metadonnees": {
                "codeSession": "201709"
            },
            "niveauAccesEffectif": "CONSULTATION",
            "numeroChangement": 5990006
        },
        {
            "idEvenementCalendrier": "3607207",
            "idUtilisateurMpo": "6253333",
            "idCalendrier": "79654",
            "communication": {
                "codeCommunication": "E-FIN_MODIF_COURS",
                "codeGroupe": "INSCR_COURS",
                "codeCategorie": "ETUDES",
                "typeCommunication": "EVENEMENT",
                "etiquettes": [],
                "visibleAuxUtilisateurs": true,
                "publiable": true
            },
            "infoCorrelationSource": {
                "codeSysteme": "SET",
                "typeDonneeSource": "inscriptions.StatutEtudiantSession",
                "idDonneeSource": "6253333-201709",
                "metadonnees": {}
            },
            "etiquettes": [],
            "horodateDebut": "2017-09-12T00:00:00-04:00[America/New_York]",
            "horodateFin": "2017-09-13T00:00:00-04:00[America/New_York]",
            "touteLaJournee": true,
            "objet": "Fin de la p195169riode de modification du choix de cours",
            "metadonnees": {
                "codeSession": "201709"
            },
            "niveauAccesEffectif": "CONSULTATION",
            "numeroChangement": 6404142
        },
        {
            "idEvenementCalendrier": "3607208",
            "idUtilisateurMpo": "6253333",
            "idCalendrier": "79654",
            "communication": {
                "codeCommunication": "E-ABAND_REMBR",
                "codeGroupe": "INSCR_COURS",
                "codeCategorie": "ETUDES",
                "typeCommunication": "EVENEMENT",
                "etiquettes": [],
                "visibleAuxUtilisateurs": true,
                "publiable": true
            },
            "infoCorrelationSource": {
                "codeSysteme": "SET",
                "typeDonneeSource": "inscriptions.StatutEtudiantSession",
                "idDonneeSource": "6253333-201709",
                "metadonnees": {
                    "horodateFinAbandon": "2017-09-19T23:59:59-04:00[America/New_York]"
                }
            },
            "etiquettes": [],
            "horodateDebut": "2017-09-19T00:00:00-04:00[America/New_York]",
            "horodateFin": "2017-09-20T00:00:00-04:00[America/New_York]",
            "touteLaJournee": true,
            "objet": "Date limite du0027abandon de cours avec remboursement des droits de scolarit195169 et autres frais pour la session du0027automne 2017 - jusquu0027195160 23h59 ",
            "metadonnees": {
                "codeSession": "201709"
            },
            "niveauAccesEffectif": "CONSULTATION",
            "numeroChangement": 6404143
        },
        {
            "idEvenementCalendrier": "3263324",
            "idUtilisateurMpo": "6253333",
            "idCalendrier": "79654",
            "communication": {
                "codeCommunication": "E-FERIE_ACT_GR",
                "codeGroupe": "CONGE",
                "codeCategorie": "AUTRES",
                "typeCommunication": "EVENEMENT",
                "etiquettes": [],
                "visibleAuxUtilisateurs": true,
                "publiable": true
            },
            "etiquettes": [],
            "horodateDebut": "2017-10-09T00:00:00-04:00[America/New_York]",
            "horodateFin": "2017-10-10T00:00:00-04:00[America/New_York]",
            "touteLaJournee": true,
            "objet": "Action de gr195162ces",
            "metadonnees": {},
            "niveauAccesEffectif": "CONSULTATION",
            "numeroChangement": 5990024
        },
        {
            "idEvenementCalendrier": "3263320",
            "idUtilisateurMpo": "6253333",
            "idCalendrier": "79654",
            "communication": {
                "codeCommunication": "E-DROIT_SCOLR",
                "codeGroupe": "DROIT_SCLRT",
                "codeCategorie": "FACTR_IMPOT",
                "typeCommunication": "EVENEMENT",
                "etiquettes": [],
                "visibleAuxUtilisateurs": true,
                "publiable": true
            },
            "etiquettes": [],
            "horodateDebut": "2017-10-15T00:00:00-04:00[America/New_York]",
            "horodateFin": "2017-10-16T00:00:00-04:00[America/New_York]",
            "touteLaJournee": true,
            "objet": "Date limite de paiement de tout solde des droits de scolarit195169 et autres frais de la session du0027automne 2017",
            "metadonnees": {
                "codeSession": "201709"
            },
            "niveauAccesEffectif": "CONSULTATION",
            "numeroChangement": 5990020
        },
        {
            "idEvenementCalendrier": "3263289",
            "idUtilisateurMpo": "6253333",
            "idCalendrier": "79654",
            "communication": {
                "codeCommunication": "E-LECTR",
                "codeGroupe": "AUTRES",
                "codeCategorie": "AUTRES",
                "typeCommunication": "EVENEMENT",
                "etiquettes": [],
                "visibleAuxUtilisateurs": true,
                "publiable": true
            },
            "etiquettes": [],
            "horodateDebut": "2017-10-30T00:00:00-04:00[America/New_York]",
            "horodateFin": "2017-11-04T00:00:00-04:00[America/New_York]",
            "touteLaJournee": true,
            "objet": "Semaine de lecture - du 30 octobre au 3 novembre inclusivement",
            "metadonnees": {
                "codeSession": "201709"
            },
            "niveauAccesEffectif": "CONSULTATION",
            "numeroChangement": 5989989
        },
        {
            "idEvenementCalendrier": "3607209",
            "idUtilisateurMpo": "6253333",
            "idCalendrier": "79654",
            "communication": {
                "codeCommunication": "E-ABAND",
                "codeGroupe": "INSCR_COURS",
                "codeCategorie": "ETUDES",
                "typeCommunication": "EVENEMENT",
                "etiquettes": [],
                "visibleAuxUtilisateurs": true,
                "publiable": true
            },
            "infoCorrelationSource": {
                "codeSysteme": "SET",
                "typeDonneeSource": "inscriptions.StatutEtudiantSession",
                "idDonneeSource": "6253333-201709",
                "metadonnees": {
                    "horodateFinAbandon": "2017-11-14T23:59:59-05:00[America/New_York]"
                }
            },
            "etiquettes": [],
            "horodateDebut": "2017-11-14T00:00:00-05:00[America/New_York]",
            "horodateFin": "2017-11-15T00:00:00-05:00[America/New_York]",
            "touteLaJournee": true,
            "objet": "Date limite du0027abandon de cours sans mention du0027195169chec et sans remboursement des droits de scolarit195169 et autres frais pour la session du0027automne 2017 - jusquu0027195160 23h59 ",
            "metadonnees": {
                "codeSession": "201709"
            },
            "niveauAccesEffectif": "CONSULTATION",
            "numeroChangement": 6404144
        }
    ],
    "erreursParCalendriers": {}
}
```

# `PUT /communication/v1/calendriers/evenements`

This route creates a new event.

## Input

Authentication is necessary.

## Parameters

This route receives four parameters. The parameter `objet` is the title of the event. The parameter `lieu` is the emplacement of the event. The parameter `descriptionHtml` is the description of the event. The parameter `horodateDebut` is the starting date. The parameter `horodateFin` is the ending date. The parameter `idCalendrier` is the calendar's ID. The parameter `idUtilisateurMpo` is the user's ID. All these parameters must JSON encoded. For example,

```json
{
    "object": "Test",
    "lieu": "PLT-2780",
    "descriptionHtml": "<p>Blah</p>",
    "horodateDebut": "2017-07-18T18:00:00.000-04:00[America/Toronto]",
    "horodateFin": "2017-07-18T19:00:00.000-04:00[America/Toronto]",
    "idCalendrier": "persInst-6253333",
    "idUtilisateurMpo": "6253333"
}
```

## Output

```json
{
    "idEvenementCalendrier": "ABMkAGY0Y2Y1ZmViLTkzOGDtNDQwN…2XRqs+###iA2sahxAAD+SgCQAQA=",
    "idUtilisateurMpo": "6253333",
    "idCalendrier": "persInst-6253333",
    "communication": {
        "codeCommunication": "E-PERSN_INSTL",
        "codeGroupe": "CALND_PERSN",
        "codeCategorie": "CALND_PERSN",
        "typeCommunication": "EVENEMENT",
        "etiquettes": [],
        "visibleAuxUtilisateurs": true,
        "publiable": true
    },
    "etiquettes": [],
    "horodateDebut": "2017-07-18T18:00:00-04:00[America/New_York]",
    "horodateFin": "2017-07-18T19:00:00-04:00[America/New_York]",
    "touteLaJournee": false,
    "objet": "Test",
    "lieu": "PLT-2780",
    "descriptionHtml": "<p>Blah</p>",
    "rappelNbMinutesAvantDebut": 15,
    "metadonnees": {
        "estOrganisateur": "true"
    },
    "niveauAccesEffectif": "MODIFICATION"
}
```

# `POST https://audit.monportail.ulaval.ca/audit/v1/journal`

## Input

No input.

## Parameters

The route takes one parameter. The parameter `entree` specifies some things such as the type of request and the IDUL of the user. The parameter must be URL encoded. For example,

```
https://audit.monportail.ulaval.ca/audit/v1/journal?entree={"typeEntree":"action","codeAction":"calendrier.ajouterEvenement.enregistrer","libelleAction":"Enregistrer","codeAcces":"josmi4"}
```

The possible types are the following:
```
{"typeEntree":"action","codeAction":"calendrier.detailEvenement.fermer","libelleAction":"Test","codeAcces":"josmi4"}
{"typeEntree":"action","codeAction":"calendrier.detailEvenement.modifier","libelleAction":"Modifier","codeAcces":"josmi4"}
```

## Output

No output.

# `DELETE /communication/v1/calendriers/evenements/:eventid`

## Input

## Parameters

## Output

# `POST /communication/v1/calendriers/evenements/:eventid`

## Input

## Parameters

## Output