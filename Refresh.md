# `GET /ul/auth/oauth/v2/refreshsession`

The base URL of this route is https://api.ulaval.ca. It is used to refresh the current session.

## Input

No input.

## Parameters

No parameters.

## Output

No output.

# `POST /auth/rafraichirtoken/`

The base URL of this route is https://monportail.ulaval.ca/auth/rafraichirtoken/. It is used to refresh authentication token.

## Input

Authentication is necessary.

## Parameters

No parameters.

## Output

```json
{
    "authentifie": true,
    "detailsToken": {
        "idClient": "l7xxb848d2669ecc41f49d0cb13u034u23df",
        "token": "<some uuid>",
        "typeToken": "Bearer",
        "dateExpiration": 1498929746282,
        "scope": "scope_test",
        "identifiantUtilisateur": "josmi4"
    },
    "utilisateurMpo": {
        "idUtilisateurMpo": "5074838",
        "idUtilisateurEna": "5074838",
        "typeUtilisateurMpo": "institutionnel",
        "numeroDossier": 5074838,
        "idDossierIndividuEtudes": "5074838",
        "identifiant": "JOSMI4",
        "nie": "122562785",
        "pidm": "5074838",
        "prenom": "John",
        "nom": "Smith",
        "pseudonyme": "John Smith",
        "courrielPrincipal": "john.smith.4@ulaval.ca",
        "sexe": "MASCULIN",
        "languePreferee": "FR",
        "daltonien": false,
        "suspendu": false,
        "acces": [],
        "numeroChangement": 2081214
    }
}
```