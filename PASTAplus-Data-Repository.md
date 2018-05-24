## Data Package Manager API

### Upload and Evaluation

#### Create Data Package

**In the Staging Directory:**
```bash
curl -i -u "uid=carylab9,o=EDI,dc=edirepository,dc=org" -H "Content-Type: application/xml" --data-binary @edi.245.1.xml -X POST https://pasta-s.lternet.edu/package/eml
```

**In the Production Directory:**
```bash
curl -i -u "uid=carylab9,o=EDI,dc=edirepository,dc=org" -H "Content-Type: application/xml" --data-binary @edi.245.1.xml -X POST https://pasta.lternet.edu/package/eml
```