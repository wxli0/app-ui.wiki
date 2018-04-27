# Enrichment Services
Note that there are subtle dependencies between services, so it is recommended to use them together. <br/>
base url: /api
## Validation Service
- URL: /validation
- Method: POST
- URL Params:
  - Required:
    - genes: [array of string] an array of gene identifiers. Integers are interpreted as NCBIGENE.
      - allowed namespaces and corresponding format:
        - ENSG
          - format: ENSG\<integer\>
        - HGNCSYMBOL
          - format: \<string\>
        - HGNC
          - format: HGNC:\<integer\>
        - UNIPROT
          - format: \<string\>
        - NCBIGENE
          - format: \<integer\>
  - Optional:
    - target: [string] target database (namespace) for conversion
      - one of "ENSG", "HGNCSYMBOL", "HGNC", "UNIPROT", "NCBIGENE"
      - case-insensitive
      - default: "HGNC"
    - organism: [string] organism identifier consisting of the first character of the first part of the full Latin organism name and the second part, concatenated
      - full list: [organism list](https://biit.cs.ut.ee/gprofiler/help.cgi?help_id=64)
      - case-insensitive
      - default: hsapiens
- Data Params:
  - Content-Type: application/json
- Success Response:
  - Code: 200
  - Content: [object]
    - unrecognized: [array of string] an array of gene identifiers unrecognizable by [g:Convert](https://biit.cs.ut.ee/gprofiler/gconvert.cgi)
    - duplicate: [object] gene identifiers converted to the same converted alias by [g:Convert](https://biit.cs.ut.ee/gprofiler/gconvert.cgi)
      - \<converted alias\>: [array of string] an array of initial aliases mapped to the same converted alias
    - geneInfo: [array of object] relevant gene information for valid, unique gene identifiers in 'genes'
      - for each object
        - initialAlias: [string] token from 'genes'
        - convertedAlias: [string] converted identifier for initialAlias under 'target' and 'organism'
    - Sample:
    ```
    {
        "unrecognized": ["ATP"],
        "duplicate": { "ENSG00000141510": ["TP53", "HGNC:11998"] },
        "geneInfo": [
          {
            "initialAlias": "TP53",
            "convertedAlias": "ENSG00000141510"
          }
        ]
    }
    ```
- Error Response:
  - Code: 400
  - Content: [object]
    - invalidTarget: [string] invalid target
    - invalidOrganism: [string] invalid organism
    - Sample:
    ```
    {
      "invalidTarget": "ENS"
    }
    ```
- Sample Call
  - Success Response
  ```
  curl --request POST \
    --url http://localhost:3000/api/validation \
    --header 'content-type: application/json' \
    --data '{
	  "genes": ["TP53",  "ATM", "ATM", "ATM", "HGNC:11998",  "123", "123", "11111111", "ATP",  "ATM", 
  "11111111111"]

  }'
  ```
  - Error Response
  ```
  curl --request POST \
    --url http://localhost:3000/api/validation \
    --header 'content-type: application/json' \
    --data '{
	  "genes": ["TP53"],
	  "target": "ENS"

  }'
  ```
- Notes:
  - When the parameter 'genes' contains pathway IDs, [g:Convert](https://biit.cs.ut.ee/gprofiler/gconvert.cgi) doesn't identify the pathway IDs as unrecognized, but rather maps it to all the genes in the corresponding pathway gene sets. 
    - e.g. `"genes": ["GO:0043525", "GO:0043523"]`

## Analysis Service
- URL: /analysis
- Method: POST
- URL Params: 
  - Required: 
    - genes: [array of string] an array of gene identifiers
      - allowed namespaces and corresponding format:
        - ENSG
          - format: ENSG\<integer\>
        - HGNCSYMBOL
          - format: \<string\>
        - HGNC
          - format: HGNC:\<integer\>
        - UNIPROT
          - format: \<string\>
        - NCBIGENE
          - format: \<integer\>
  - Optional:
    - orderedQuery: [bool] genes are placed in some biologically meaningful order
      - default: false
      - 1 for true, 0 for false, no other implicit conversion is allowed
    - userThr: [number] user-specified p-value threshold, results with a larger p-value are excluded
      - range: [0, 1]
      - default: 0.05
      - no implicit conversion is allowed
    - minSetSize: [number] minimum size of functional category, smaller categories are excluded
      - default: 5
      - no implicit conversion is allowed
    - maxSetSize: [number] maximum size of functional category, larger categories are excluded
      - default: 200
      - no implicit conversion is allowed
    - thresholdAlgo: [string] the algorithm used for determining the significance threshold
      - one of "fdr", "analytical", "bonferroni"
      - default: "fdr"
    - custbg: [array of string] an array of gene identifiers used as a custom statistical background
      - default: 
- Data Params:
  - Content-Type: application/json
- Success Response:
  - Code: 200
  - Content: [object]
    - pathwayInfo: [object] pathway information keyed by pathway ID
      - p-value: [number] enrichment p-value
      - description: [string] description of the term
      - intersection: [array of string] gene identifiers in 'genes' that are in the pathway
    - Sample:
    ```
    {
	"pathwayInfo": {
		"GO:0006354": {
			"p-value": 0.0087,
			"description": "DNA-templated transcription, elongation",
			"intersection": [
				"AFF4"
			]
		},
		"GO:0006368": {
			"p-value": 0.0087,
			"description": "transcription elongation from RNA polymerase II promoter",
			"intersection": [
				"AFF4"
			]
		},
		"REAC:674695": {
			"p-value": 0.00775,
			"description": "RNA Polymerase II Pre-transcription Events",
			"intersection": [
				"AFF4"
			]
		}
    }
    ```
- Error Response:
  - Code: 400
  - Content: [string] relevant error message 
  - Sample:
  ```
  ERROR: ERROR: userThrVal should be in (0, 1]
  ```
- Sample Call:
  - Success Response
  ```
  curl --request POST \
    --url http://localhost:3000/api/analysis \
    --header 'content-type: application/json' \
    --data '{
	  "genes": ["AFF4"],
	  "userThr": 0.8,
	  "thresholdAlgo": "analytical"
  }'
  ```
  - Error Response:
  ```
  curl --request POST \
    --url http://localhost:3000/api/analysis \
    --header 'content-type: application/json' \
    --data '{
	  "genes": ["AFF4"],
	  "userThr": 4
  }'
  ```
- Notes: 
  - The value of pathwayInfo in the output can be used as the content for 'pathwayInfoList' parameter for visualization service.
  - Only Gene Ontology Biological Process and Reactome terms are queried.
    - Gene Ontology version: Ensembl v90 / Ensembl Genomesv37
    - Reactome version: v56

## Visualization Service
- URL: /visualization
- Method: POST
- URL Params: 
  - Required:
    - pathwayInfoList: [object] 
      - \<GO/REACTOME pathway ID\>: [object] additional pathway information in JSON format, allowing arbitrary key-value pairs
        - allow fields other than the output from analysis service (i.e. ('p-value', 'description', 'intersection')
          - e.g. colour
  - Optional:
    - cutoff: [number] construct edges between the nodes whose similarity rate is ≥ cutoff
      - range: [0, 1]
      - default: 0.375
      - no implicit conversion is allowed
    - OCWeight: [number] weight for Jaccard coefficient
      - range: [0, 1]
      - default: 0.5 (if neither OCWeight nor JCWeight is specified)
      - no implicit conversion is allowed
    - JCWeight: [number] weight for overlap coefficient
      - range: [0, 1]
      - default: 0.5 (if neither OCWeight nor JCWeight is specified)
      - no implicit conversion is allowed
- Data Params:
  - Content-Type: application/json
- Success Response:
  - Code: 200
  - Content: [object]
    - unrecognized: [array of string] an array of pathway IDs that don't exist in [g:Profiler database](https://github.com/PathwayCommons/app-ui/blob/development/src/server/enrichment/visualization/pathway-table/hsapiens.pathways.NAME.gmt)
    - graph: [object] graph (node and edge) information in [cytoscape.js](http://js.cytoscape.org/#notation/elements-json) format
      - elements: [object]
        - nodes: [array of object]
          - for each node in the array: 
          - data: [object]
            - id: [string] GO/REACTOME ID
            - \<other attributes from 'pathwayInfoList'\>: [string] associated value for the key from 'pathwayInfoList'
              - e.g: p-value: 1
        - edges: [array of object]
          - for each edge in the array: 
          - data: [object]
            - id: [string] source and target pathway IDs concatenated by _
            - source: [string] source GO/REACTOME pathway ID
            - target: [string] target GO/REACTOME pathway ID
            - similarity: [number] JC/OC similarity rate between the two gene sets of source and target pathways
            - intersection: [array of string] intersection set of the two gene sets of source and target pathways
    - Sample:
    ```
    {
		"unrecognized": [],
		"graph": {
			"elements": {
				"nodes": [
					{
						"data": {
							"id": "GO:0043525",
							"description": "hello"
						}
					},
					{
						"data": {
							"id": "GO:0043523",
							"pValue": 0.05
						}
					}
				],
				"edges": [
					{
						"data": {
							"id": "GO:0043525_GO:0043523",
							"source": "GO:0043525",
							"target": "GO:0043523",
							"similarity": 0.6294416243654822,
							"intersection": [
								"AIFM1",
								"ASCL1"
							]
						}
					}
				]
			}
		}
	}
    ```    
- Error Response:
  - Code: 400
  - Content: [string] relevant error message
  - Sample:
  ```
  ERROR: OCWeight + JCWeight should be 1
  ```
- Sample Call: 
  - Success Response:
  ```
  curl --request POST \
    --url http://localhost:3000/api/visualization \
    --header 'content-type: application/json' \
    --data '{ 
	  "pathwayInfoList": { 
	  "GO:0043525": {"description": "RNA Polymerase II Transcription Elongation"}, 
	  "GO:0043523": {"pValue": 0.05} 
    },
	  "cutoff": 0
  }'
  ```
  - Error Response:
  ```
  curl --request POST \
    --url http://localhost:3000/api/visualization \
    --header 'content-type: application/json' \
    --data '{ 
	  "pathwayInfoList": { 
	  "GO:0043523": {"pValue": 0.05} 
    },
	  "cutoff": 4
  }'
  ```

- Notes:
  - If there are duplicate keys (pathway IDs) in 'pathwayInfoList', error message won't be generated and the latter value for the key will automatically override the previous one.
    - e.g. `{GO:0043525: {pvalue: 1}, GO:0043525: {userThr: 0.8}} => {GO:0043525: {userThr: 0.8}}`
  - If optional parameters JCWeight and OCWeight are both specified, JCWeight + OCWeight should be 1.
  - Only Gene Ontology Biological Process and Reactome terms are supported.
    - Gene Ontology version: Ensembl v90 / Ensembl Genomesv37
    - Reactome version: v56

## Version Updates
- We are using a fixed version of [g:Profiler Ensembl 90, Ensembl Genomes 37](https://biit.cs.ut.ee/gprofiler_archive3/r1741_e90_eg37/web/) and [g:Convert  Ensembl 90, Ensembl Genomes 37](https://biit.cs.ut.ee/gprofiler_archive3/r1741_e90_eg37/web/gconvert.cgi)
- Updates to other versions
  - update [gProfilerURL](https://github.com/PathwayCommons/app-ui/blob/development/src/server/enrichment/analysis/enrichment.js#L26) in enrichment.js
  - update [gConvertURL](https://github.com/PathwayCommons/app-ui/blob/development/src/server/enrichment/validation/index.js#L23)
  - update [GO/REACTOME pathway database file](https://github.com/PathwayCommons/app-ui/blob/development/src/server/enrichment/visualization/pathway-table/hsapiens.pathways.NAME.gmt) by gProfiler->g:GOSt ->options ->Show advanced options -> Download g:Profiler data as GMT -> name
 
