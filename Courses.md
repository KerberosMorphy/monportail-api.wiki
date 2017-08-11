For these routes, the base URL is https://sitescours.monportail.ulaval.ca/.

# `GET /services/listecours/cours/`

This route returns all the courses in a given session.

## Input

Authentication is necessary.

## Parameters

This route takes three parameters. The parameter `codesession` is the ID of the session to view. It starts with the year of the session and then a special code to specify if it is a winter, summer or autumn session. For winter, the code is `01`. For summer, the code is `05`. For autumn, the code is `09`. The parameter `degreinformation` indicates the type of information. The only value I have seen is `SIMPLE`. The parameter `idutilisateurena` is the ID of the user. The parameters must be URL encoded (i.e. `/services/listecours/cours/?codesession=201701&degreinformation=SIMPLE&idutilisateurena=6253333`)

## Output

```json
{
    "idUtilisateurEna": "6253333",
    "codeSession": "201701",
    "filtreTypesCours": [],
    "filtreTypesParticipationCours": [],
    "sitesSuivis": [
        {
            "resultatsEtudiant": {
                "noteFinalePubliee": true
            },
            "indicateurReussite": {
                "type": "VERT"
            },
            "urlMaReussite": "https://sitescours.monportail.ulaval.ca/analytique/evenement/lien?codeOrigine=MPO_INDIC_COURS&codeDestination=AALR_MA_REUSSITE&url=https%3A%2F%2Fsitescours.monportail.ulaval.ca%2Fena%2Fsite%2Fmareussite%3FidSite%3D73876",
            "idSite": "73876",
            "titrePersonnalise": "Conception et analyse d'algorithmes",
            "idUtilisateurEna": "6253333",
            "roles": [
                "ETUDIANT"
            ],
            "urlSite": "https://sitescours.monportail.ulaval.ca/ena/site/accueil?idSite=73876",
            "typeSite": "COURS",
            "sitePublie": true,
            "siteAccessibleEtudiant": true,
            "periodeAccessibiliteEtudiante": {
                "dateDebut": "2017-07-01T12:41:08-0400"
            },
            "codeCoursPrincipal": "IFT-3001",
            "periodeCours": {
                "dateDebut": "2017-01-09T00:00:00-0500",
                "dateFin": "2017-04-30T00:00:00-0400"
            },
            "sectionsSiteUtilisateur": [
                {
                    "sectionSite": {
                        "idSectionSite": "73876-201701-12992",
                        "idSectionCours": "201701-12992",
                        "titreSectionSite": "Conception et analyse d'algorithmes",
                        "codeSession": "201701",
                        "nrc": "12992",
                        "codeCours": "IFT-3001",
                        "idUniteAdministrativeResponsableCours": "036",
                        "idSousUniteAdministrativeResponsableCours": "03615",
                        "sectionCoursGde": true,
                        "sectionSiglePrincipal": true,
                        "formuleEnseignement": {
                            "codeFormuleEnseignement": "P"
                        },
                        "codeGroupe": "A",
                        "idsEnseignants": [
                            1094788
                        ]
                    },
                    "idUtilisateurEna": "6253333",
                    "abandonne": false,
                    "enseignee": false
                }
            ]
        },
        {
            "resultatsEtudiant": {
                "noteFinalePubliee": true
            },
            "indicateurReussite": {
                "type": "VERT"
            },
            "urlMaReussite": "https://sitescours.monportail.ulaval.ca/analytique/evenement/lien?codeOrigine=MPO_INDIC_COURS&codeDestination=AALR_MA_REUSSITE&url=https%3A%2F%2Fsitescours.monportail.ulaval.ca%2Fena%2Fsite%2Fmareussite%3FidSite%3D76858",
            "idSite": "76858",
            "titrePersonnalise": "\u00c9thique et professionnalisme",
            "idUtilisateurEna": "6253333",
            "roles": [
                "ETUDIANT"
            ],
            "urlSite": "https://sitescours.monportail.ulaval.ca/ena/site/accueil?idSite=76858",
            "typeSite": "COURS",
            "sitePublie": true,
            "siteAccessibleEtudiant": true,
            "periodeAccessibiliteEtudiante": {
                "dateDebut": "2017-07-01T12:41:08-0400"
            },
            "codeCoursPrincipal": "PHI-3900",
            "periodeCours": {
                "dateDebut": "2017-01-09T00:00:00-0500",
                "dateFin": "2017-04-30T00:00:00-0400"
            },
            "sectionsSiteUtilisateur": [
                {
                    "sectionSite": {
                        "idSectionSite": "76858-201701-13986",
                        "idSectionCours": "201701-13986",
                        "titreSectionSite": "\u00c9thique et professionnalisme",
                        "codeSession": "201701",
                        "nrc": "13986",
                        "codeCours": "PHI-3900",
                        "idUniteAdministrativeResponsableCours": "040",
                        "idSousUniteAdministrativeResponsableCours": "04000",
                        "sectionCoursGde": true,
                        "sectionSiglePrincipal": true,
                        "formuleEnseignement": {
                            "codeFormuleEnseignement": "P"
                        },
                        "codeGroupe": "A",
                        "idsEnseignants": [
                            1043234
                        ]
                    },
                    "idUtilisateurEna": "6253333",
                    "abandonne": false,
                    "enseignee": false
                }
            ]
        },
        {
            "resultatsEtudiant": {
                "noteFinalePubliee": true
            },
            "indicateurReussite": {
                "type": "AUCUN",
                "raisonAucunIndicateur": "NON_PARTICIPANT"
            },
            "idSite": "74432",
            "titrePersonnalise": "Sant\u00e9 et s\u00e9curit\u00e9 au travail : notions de base",
            "idUtilisateurEna": "6253333",
            "roles": [
                "ETUDIANT"
            ],
            "urlSite": "https://sitescours.monportail.ulaval.ca/ena/site/accueil?idSite=74432",
            "typeSite": "COURS",
            "sitePublie": true,
            "siteAccessibleEtudiant": true,
            "periodeAccessibiliteEtudiante": {
                "dateDebut": "2017-07-01T12:41:08-0400"
            },
            "codeCoursPrincipal": "MED-1100",
            "periodeCours": {
                "dateDebut": "2017-01-09T00:00:00-0500",
                "dateFin": "2017-04-30T00:00:00-0400"
            },
            "sectionsSiteUtilisateur": [
                {
                    "sectionSite": {
                        "idSectionSite": "74432-201701-12137",
                        "idSectionCours": "201701-12137",
                        "titreSectionSite": "Sant\u00e9 et s\u00e9curit\u00e9 au travail : notions de base",
                        "codeSession": "201701",
                        "nrc": "12137",
                        "codeCours": "MED-1100",
                        "idUniteAdministrativeResponsableCours": "030",
                        "idSousUniteAdministrativeResponsableCours": "03028",
                        "sectionCoursGde": true,
                        "sectionSiglePrincipal": true,
                        "formuleEnseignement": {
                            "codeFormuleEnseignement": "D"
                        },
                        "codeGroupe": "Z1",
                        "idsEnseignants": [
                            208518
                        ]
                    },
                    "idUtilisateurEna": "6253333",
                    "abandonne": false,
                    "enseignee": false
                }
            ]
        }
    ],
    "sitesEnseignes": [],
    "autresSites": [],
    "sectionsCoursSansSite": [
        {
            "idUtilisateurEna": "6253333",
            "roles": [
                "ETUDIANT"
            ],
            "creationSitePermise": false,
            "sectionCours": {
                "idSectionCours": "201701-17715",
                "codeSession": "201701",
                "nrc": "17715",
                "idCours": "GLO-3013-201209",
                "sigleMatiere": "GLO",
                "numero": "3013",
                "codeCours": "GLO-3013",
                "titreSectionCours": "Projet de conception multidisciplinaire",
                "periodeSectionCours": {
                    "dateDebut": "2017-01-09T00:00:00-0500",
                    "dateFin": "2017-04-30T00:00:00-0400"
                },
                "idUniteAdministrativeResponsable": "036",
                "idSousUniteAdministrativeResponsable": "03615",
                "formationContinue": false,
                "gde": true,
                "typeCours": "COURS",
                "statutSectionCours": "ACTIVE",
                "modeEnseignement": {
                    "codeModeEnseignement": "R",
                    "nomModeEnseignement": "R\u00e9gulier"
                },
                "modeNotation": "ALPHABETIQUE",
                "sectionCoursPrincipale": true,
                "idsEnseignants": [
                    368371
                ],
                "formuleEnseignement": {
                    "codeFormuleEnseignement": "P"
                },
                "codeGroupe": "A"
            }
        }
    ],
    "creationSiteDeveloppementPermise": false,
    "indicateursReussiteMasques": false,
    "afficherRappelIndicateursMasques": false,
    "indicSitesRoleInviteLecteur": false,
    "utilisateursEna": {}
}
```