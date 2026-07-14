# Transformations DataWeave avec MuleSoft 4 — De JSON à XML, JSON et CSV

> **Projet de cours** · *Guide complet MuleSoft 4.X pour débutants*
> Développé avec **Anypoint Code Builder** (ACB) · Port `8086` · Base path `/dw-basic`

---

## Pourquoi ce projet ?

Dans l'intégration d'entreprise, les systèmes ne parlent pas tous le même langage. Un backend Salesforce renvoie du XML, votre API REST attend du JSON, et l'équipe Finance n'accepte que du CSV. **DataWeave 2.0** résout ce problème élégamment — sans code Java, sans bibliothèques tierces.

Ce projet démontre les trois transformations les plus fréquentes sur un modèle `Account` Salesforce réel.

---

## Ce que vous allez apprendre

| Flux | Transformation | Concept clé |
|------|---------------|-------------|
| `json-to-xml` | JSON → XML | `output application/xml` |
| `xml-to-json` | XML → JSON | `output application/json` |
| `json-to-csv` | JSON → CSV | Aplatissement d'objets imbriqués |

Et transversalement : **le composant Transform Message**, le **générateur de transformation visuel** d'ACB, et les **métadonnées personnalisées**.

---

## Structure du projet

```
src/main/mule/
  dataweave-basic-transformation.xml   ← Les 3 flux + config HTTP Listener
  global-configs.xml                   ← Réservé (vide)

src/main/resources/
  application-types.xml                ← Schémas de métadonnées (Account JSON/XML/CSV)
  examples/
    Acount example.json
    Account example.xml
    Acount example.csv

src/test/resources/
  embedded-dw_*/                       ← Données de prévisualisation DataWeave
```

---

## Le composant Transform Message

C'est **le processeur central** de toute transformation dans Mule 4. En XML, il ressemble à ceci :

```xml
<ee:transform doc:id="kntlvq" doc:name="Transform">
  <ee:message>
    <ee:set-payload doc:id="evpevf"><![CDATA[
      %dw 2.0
      output application/xml
      ---
      { "Account": { "Name": payload.Account.Name } }
    ]]></ee:set-payload>
  </ee:message>
</ee:transform>
```

**Deux `doc:id` à retenir :**

- `doc:id` sur `<ee:transform>` → lie le composant à ses **métadonnées** dans `application-types.xml`
- `doc:id` sur `<ee:set-payload>` → lie le script à son **dossier de prévisualisation** `embedded-dw_<id>-doc0/`

---

## Anatomie d'un script DataWeave

Tout script DataWeave a trois parties séparées par `---` :

```
%dw 2.0              ← version + directive de sortie
output application/xml
---
{                    ← corps : l'expression de transformation
  "Account": {
    "Name": payload.Account.Name
  }
}
```

La directive `output` est ce qui change d'un flux à l'autre. Le corps reste structurellement identique.

---

## Les 3 flux expliqués

### Flux 1 · JSON → XML  `POST /dw-basic/json-to-xml`

Reçoit un objet JSON `Account` et le convertit en XML structuré.

```
%dw 2.0
output application/xml
---
{ "Account": { "Name": payload.Account.Name, ... } }
```

> **À noter :** ce flux est le seul à restreindre la méthode HTTP via `allowedMethods="POST"`.

---

### Flux 2 · XML → JSON  `POST /dw-basic/xml-to-json`

Reçoit un XML `<Account>` et produit du JSON. La navigation est **identique** qu'en JSON : `payload.Account.Name` fonctionne dans les deux cas.

```
%dw 2.0
output application/json
---
{ "Account": { "Name": payload.Account.Name, ... } }
```

> **Astuce :** les valeurs XML sont des chaînes après parsing. Utilisez `as Number` si besoin de cast.

---

### Flux 3 · JSON → CSV  `POST /dw-basic/json-to-csv`

Le CSV est **plat** — pas d'imbrication possible. L'objet `BillingAddress` est donc aplati en notation point :

```
%dw 2.0
output application/csv
---
{
  "Name": payload.Account.Name,
  "BillingAddress.City": payload.Account.BillingAddress.City,
  "BillingAddress.Country": payload.Account.BillingAddress.Country
}
```

La ligne d'en-tête est générée automatiquement depuis les noms de clés.

---

## Métadonnées personnalisées — le vrai pouvoir d'ACB

Sans métadonnées, l'éditeur Transform Message est aveugle. Avec, vous obtenez :

- ✅ L'arbre des champs d'entrée et de sortie
- ✅ L'autocomplétion (`payload.Account.` → `Name`, `Phone`, `BillingAddress`...)
- ✅ La prévisualisation en temps réel sans déploiement

### Où sont-elles stockées ?

Dans `src/main/resources/application-types.xml`. Ce fichier déclare :

1. **Le catalogue de types** (`<types:catalog>`) — les schémas nommés
2. **Les enrichissements** (`<types:enrichment>`) — qui associent chaque type à un composant via `doc:id`

### Les 3 types de ce projet

| Nom | Format | Défini par |
|-----|--------|------------|
| `Account Json` | JSON | Type DataWeave fermé `{|...|}`  depuis `Acount example.json` |
| `Account XML` | XML | Exemple `Account example.xml` |
| `Account CSV` | CSV | Type DataWeave `Array<{|...|}>` depuis `Acount example.csv` |

### Les liaisons enrichissement

```
#kntlvq  →  json-to-xml  :  entrée Account Json  / sortie Account XML
#xdcppp  →  xml-to-json  :  entrée Account XML   / sortie Account Json
#ozxqgx  →  json-to-csv  :  entrée Account Json  / sortie Account CSV
```

> **`{| ... |}`** = type d'objet *fermé* en DataWeave. Seuls les champs déclarés sont valides — ACB s'en sert pour l'autocomplétion et la validation.

### Définir des métadonnées dans ACB — en 3 clics

1. Cliquer sur le composant Transform Message dans le canvas
2. Icône crayon → **Payload d'entrée** → choisir **Exemple** ou **Schéma** → sélectionner le fichier
3. Répéter pour le **Payload de sortie**

ACB écrit automatiquement l'entrée dans `application-types.xml` et peuple les arbres de champs.

---

## Aperçu DataWeave (Playground)

Le bouton **Aperçu** exécute votre script **localement, sans déploiement**, sur les données du dossier `embedded-dw_<docId>-doc0/`.

```
doc:id de <ee:set-payload>  →  dossier playground
evpevf  →  embedded-dw_evpevf-doc0/   (json-to-xml)
igenjm  →  embedded-dw_igenjm-doc0/   (xml-to-json)
axsezd  →  embedded-dw_axsezd-doc0/   (json-to-csv)
```

---

## Données d'exemple

Le payload Account utilisé dans tous les tests :

```json
{
  "Account": {
    "Name": "Global Tech Solutions",
    "Phone": "(555) 987-6543",
    "Industry": "Technology",
    "NumberOfEmployees": 250,
    "BillingAddress": {
      "Street": "123 Innovation Way",
      "City": "San Francisco",
      "State": "CA",
      "PostalCode": "94105",
      "Country": "USA"
    }
  }
}
```

---

## Lancer et tester

**Démarrer l'application dans ACB :**
```
F5  →  Run Mule Application  →  port 8086
```

**Tester avec cURL :**
```bash
# JSON → XML
curl -X POST http://localhost:8086/dw-basic/json-to-xml \
  -H "Content-Type: application/json" \
  -d @"src/main/resources/examples/Acount example.json"

# XML → JSON
curl -X POST http://localhost:8086/dw-basic/xml-to-json \
  -H "Content-Type: application/xml" \
  -d @"src/main/resources/examples/Account example.xml"

# JSON → CSV
curl -X POST http://localhost:8086/dw-basic/json-to-csv \
  -H "Content-Type: application/json" \
  -d @"src/main/resources/examples/Acount example.json"
```

Une **collection Postman** est disponible à la racine du projet :
`MuleSoft 4.X Complete Guide For Beginners.postman_collection.json`

---

## Points clés à retenir

| Concept | En une phrase |
|---------|---------------|
| `output` directive | Change le format de sortie — c'est la seule différence entre les 3 scripts |
| `doc:id` dual | Sur `<ee:transform>` : métadonnées. Sur `<ee:set-payload>` : playground |
| Objet fermé `{||}` | Schéma strict = autocomplétion + validation dans ACB |
| Aplatissement CSV | `"BillingAddress.City": payload.Account.BillingAddress.City` |
| Aperçu DataWeave | Exécution locale, zéro déploiement, données depuis `embedded-dw_*` |

---

## Ressources

- [Transform Message — Documentation MuleSoft](https://docs.mulesoft.com/mule-runtime/4.4/transform-component-about)
- [DataWeave 2.0 — Référence du langage](https://docs.mulesoft.com/dataweave/2.4/)
- [Formats DataWeave (JSON, XML, CSV...)](https://docs.mulesoft.com/dataweave/2.4/dataweave-formats)
- [Anypoint Code Builder](https://docs.mulesoft.com/anypoint-code-builder/latest/)
- [Documentation générale MuleSoft](https://docs.mulesoft.com/general/)