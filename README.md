# workshop

<img width="574" height="182" alt="image" src="https://github.com/user-attachments/assets/809a20a5-370f-4048-9fb6-94c7a690207b" />

<img width="924" height="470" alt="image" src="https://github.com/user-attachments/assets/571b48d8-8a85-42c1-9bab-25e494e08ee2" />

Check node version

```
node -v
```

```
nvm install -lts
```

```
npm install pnpm -g
```

Delete node_modules

```
pnpm install
```

```
pnpm _build
```

create workspace
```
{
  "locale": {
    "layers": {
      "OSM": {
        "display": true,
        "format": "tiles",
        "URI": "https://{a-c}.tile.openstreetmap.org/{z}/{x}/{y}.png",
        "attribution": {
          "© OpenStreetMap": "http://www.openstreetmap.org/copyright"
        }
      },
      "locations": {
        "dbs": "NEON",
        "display": true,
        "format": "wkt",
        "table": "locations",
        "geom": "geom",
        "srid": "4326",
        "qID": "id",
        "draw": {
          "polygon": true
        },
        "infoj": [
          {
            "type": "geometry",
            "display": true,
            "field": "geom",
            "fieldfx": "ST_asGeoJSON(geom)",
            "dependents": [
              "pin"
            ],
            "edit": {
              "geometry": true
            }
          },
          {
            "type": "pin",
            "label": "ST_PointOnSurface",
            "field": "pin",
            "fieldfx": "ARRAY[ST_X(ST_PointOnSurface(geom)),ST_Y(ST_PointOnSurface(geom))]"
          },
          {
            "title": "Notes",
            "field": "notes",
            "type": "textarea",
            "edit": true
          }
        ]
      }
    }
  }
}
```

create `.env`
```
WORKSPACE="file:/public/workspace.json"
```

```
pnpm install vercel
pnpm vercel
```

<img width="926" height="187" alt="image" src="https://github.com/user-attachments/assets/065c94f4-fc6f-4741-aed8-5e1aa0ea6ced" />

<img width="624" height="498" alt="image" src="https://github.com/user-attachments/assets/803f27b8-2a96-45c7-a040-e29b4c50fdba" />


remove env from .vercelignore


<img width="1261" height="593" alt="image" src="https://github.com/user-attachments/assets/c9e7e220-a298-4443-b3b3-d0591c7dad18" />
