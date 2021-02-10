[HGV.Texte](http://aquila.zaw.uni-heidelberg.de/texte/HGV-Texte.html) is a submodule of [HGV](https://github.com/Edelweiss/hgv)

* residing under **public/texte**
* retrieving its routing configuration from **hgv/src/Papyrillio/Hgvbundle/Resources/config/routing.yml**
* using the following regex to build the new paths

`id: "([^;]+;[^;]*;[^;]*;[^;]+;[^;]*;[^;]*|[^;]+;[^;]*;[^;]+)" # Publikation, Band*, ZusBand*, Nummer, Seite*, zusaetzlich* `

## Styles and Layout

CSS

    <link rel="stylesheet" type="text/css" href="HGV-Paragr.css">