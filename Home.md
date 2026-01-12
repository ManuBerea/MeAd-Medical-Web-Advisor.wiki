# MeAd - Medical Web Advisor Wiki

**Tags:** project, infoiasi, wade, web

MeAd is a multimedia learning experience for high-school students. It explores medical conditions and their impact on the human body, plus population context across towns, countries, and continents.

## Project scope (summary)
- Medical conditions explorer: symptoms, risk factors, images, and WikiDoc summaries.
- Geography explorer: population totals, population density, cultural factors, and Wikipedia summaries.
- Linked Open Data (RDF/SPARQL) integration: Wikidata, DBpedia
- API integration: Wikipedia, WikiDoc
- Local SPARQL endpoints for the RDF datasets.

## Progress log
- Initial architecture and data model finalized for conditions + geography.
- Conditions service implemented with Wikidata/DBpedia enrichment and WikiDoc summaries.
- Geography service implemented with Wikidata/DBpedia enrichment and Wikipedia summaries.
- React UI implemented for medical and geography explorers.
- OpenAPI specifications added for both services.
- Scholarly documentation published and updated.

## Deliverables (all referenced)
- Scholarly report:  
  https://github.com/ManuBerea/MeAd-Medical-Web-Advisor/blob/main/docs/scholarly-report.html

- Domain and data model:  
  https://github.com/ManuBerea/MeAd-Medical-Web-Advisor/blob/main/docs/domain-and-data-model.md

- OpenAPI specs:  
  https://github.com/ManuBerea/MeAd-Medical-Web-Advisor/tree/main/contracts/openapi/openapi-conditions.yaml  
  https://github.com/ManuBerea/MeAd-Medical-Web-Advisor/tree/main/contracts/openapi/openapi-geography.yaml

- Postman collection:  
  https://github.com/ManuBerea/MeAd-Medical-Web-Advisor/blob/main/docs/postman/MeAd-Services.postman_collection.json

- Backend services:  
  https://github.com/ManuBerea/MeAd-Medical-Web-Advisor/tree/main/mead-conditions-service  
  https://github.com/ManuBerea/MeAd-Medical-Web-Advisor/tree/main/mead-geography-service

- Frontend:  
  https://github.com/ManuBerea/MeAd-Medical-Web-Advisor/tree/main/mead-ui

## APIs
- Conditions API base: `http://localhost:8081/mead-conditions-service/api/v1`
- Geography API base: `http://localhost:8082/mead-geography-service/api/v1`