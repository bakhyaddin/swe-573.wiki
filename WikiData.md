WikiData API uses SparQL RDF query language to retrieve data wiki's database
# SparQL Query example

This query fetches 20 American musicians whose father is also a musician
```
SELECT ?musicianLabel ?fatherLabel
WHERE
{
  ?musician wdt:P31 wd:Q5.
  ?musician wdt:P27 wd:Q30.
  ?musician wdt:P106 wd:Q639669.
  ?musician wdt:P22 ?father.
  ?father wdt:P106 wd:Q639669.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
LIMIT 20
```

## Result in JSON
```
[
    {"musicianLabel":"Jackie Jackson","fatherLabel":"Joseph Jackson"},
    {"musicianLabel":"Michael Jackson","fatherLabel":"Joseph Jackson"},
    {"musicianLabel":"Taryll Jackson","fatherLabel":"Tito Jackson"},
    {"musicianLabel":"Holly Williams","fatherLabel":"Hank Williams Jr."},
    {"musicianLabel":"Charles Ives","fatherLabel":"George Ives"},
    {"musicianLabel":"Questlove","fatherLabel":"Lee Andrews"},
    {"musicianLabel":"Inara George","fatherLabel":"Lowell George"},
    {"musicianLabel":"Shawnna","fatherLabel":"Buddy Guy"},
    {"musicianLabel":"Lurrie Bell","fatherLabel":"Carey Bell"},
    {"musicianLabel":"Brian Wilson","fatherLabel":"Murry Wilson"},
    {"musicianLabel":"David McCallum","fatherLabel":"David McCallum, Sr."},
    {"musicianLabel":"Abe Laboriel, Jr.","fatherLabel":"Abraham Laboriel"},
    {"musicianLabel":"Marlon Jackson","fatherLabel":"Joseph Jackson"},
    {"musicianLabel":"Thomas Newman","fatherLabel":"Alfred Newman"},
    {"musicianLabel":"Billie Holiday","fatherLabel":"Clarence Holiday"},
    {"musicianLabel":"Janet Jackson","fatherLabel":"Joseph Jackson"},
    {"musicianLabel":"Tito Jackson","fatherLabel":"Joseph Jackson"},
    {"musicianLabel":"Pam Tillis","fatherLabel":"Mel Tillis"},
    {"musicianLabel":"Carl Wilson","fatherLabel":"Murry Wilson"},
    {"musicianLabel":"Mickey Hart","fatherLabel":"Lenny Hart"}
]
```

## Meaning of Prefixes
* wd: <http://www.wikidata.org/entity/>
* wds: <http://www.wikidata.org/entity/statement/>
* wdv: <http://www.wikidata.org/value/>
* wdt: <http://www.wikidata.org/prop/direct/>
* wikibase: <http://wikiba.se/ontology#>
* p: <http://www.wikidata.org/prop/>
* ps: <http://www.wikidata.org/prop/statement/>
* pq: <http://www.wikidata.org/prop/qualifier/>
* rdfs: <http://www.w3.org/2000/01/rdf-schema#>
* bd: <http://www.bigdata.com/rdf#>

## Code Examples
**JavaScript**
```
class SPARQLQueryDispatcher {
	constructor( endpoint ) {
		this.endpoint = endpoint;
	}

	query( sparqlQuery ) {
		const fullUrl = this.endpoint + '?query=' + encodeURIComponent( sparqlQuery );
		const headers = { 'Accept': 'application/sparql-results+json' };

		return fetch( fullUrl, { headers } ).then( body => body.json() );
	}
}

const endpointUrl = 'https://query.wikidata.org/sparql';
const sparqlQuery = `
SELECT ?musicianLabel ?fatherLabel
WHERE 
{
  ?musician wdt:P31 wd:Q5.
  ?musician wdt:P27 wd:Q30.
  ?musician wdt:P106 wd:Q639669.
  ?musician wdt:P22 ?father.
  ?father wdt:P106 wd:Q639669.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}

LIMIT 20`;

const queryDispatcher = new SPARQLQueryDispatcher( endpointUrl );
queryDispatcher.query( sparqlQuery ).then( console.log );
```
**Python**
```
import sys
from SPARQLWrapper import SPARQLWrapper, JSON

endpoint_url = "https://query.wikidata.org/sparql"

query = """
SELECT ?musicianLabel ?fatherLabel
WHERE 
{
  ?musician wdt:P31 wd:Q5.
  ?musician wdt:P27 wd:Q30.
  ?musician wdt:P106 wd:Q639669.
  ?musician wdt:P22 ?father.
  ?father wdt:P106 wd:Q639669.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}

LIMIT 20"""


def get_results(endpoint_url, query):
    user_agent = "WDQS-example Python/%s.%s" % (sys.version_info[0], sys.version_info[1])
    sparql = SPARQLWrapper(endpoint_url, agent=user_agent)
    sparql.setQuery(query)
    sparql.setReturnFormat(JSON)
    return sparql.query().convert()


results = get_results(endpoint_url, query)

for result in results["results"]["bindings"]:
    print(result)
```

## Useful Resources
sparql for beginners: <https://www.youtube.com/watch?v=kJph4q0Im98>