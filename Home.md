[HGV.Texte](http://aquila.zaw.uni-heidelberg.de/texte/HGV-Texte.html) is a submodule of [HGV](https://github.com/Edelweiss/hgv)

* residing under **public/texte**
* retrieving its routing configuration from **hgv/src/Papyrillio/Hgvbundle/Resources/config/routing.yml**
* using the following regex to build the new paths

`id: "([^;]+;[^;]*;[^;]*;[^;]+;[^;]*;[^;]*|[^;]+;[^;]*;[^;]+)" # Publikation, Band*, ZusBand*, Nummer, Seite*, zusaetzlich* `

## Styles and Layout

CSS

    <link rel="stylesheet" type="text/css" href="HGV-Paragr.css">

## Update from Aquila mySQL/mariaDB datase

```sql
SELECT 
  concat('<P><A HREF="https://aquila.zaw.uni-heidelberg.de/ddb/', publikation, ';', IF(band AND band > 0, band, ''), ';', zusBand, ';', nummer, ';', seite, ';', zusaetzlich, '" TARGET="HGV">', publikationLang, '</A></P>')
FROM
  hgv
WHERE
  DATE(modifiedAt) = '2022-02-03'
GROUP BY
  hgvId
ORDER BY
  publikation, band, zusBand, nummer, seite, zusaetzlich
```
