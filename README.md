# Open-OverLeaf for home servers

These files install [Open-OverLeaf](https://github.com/Hariprashad-Ravikumar/Open-OverLeaf), a LaTeX editor that you host yourself, from the app stores on Unraid and Umbrel. TeX Live is included, so the download is about 3 GB.

## Umbrel

In the App Store, open the menu in the top right, choose **Community App Stores** and add this address:

```
https://github.com/Hariprashad-Ravikumar/open-overleaf-apps
```

Then open the new store and install Open-OverLeaf.

## Unraid

Search for Open-OverLeaf in Community Apps. Until it is listed there, save [templates/open-overleaf.xml](templates/open-overleaf.xml) in `/boot/config/plugins/dockerMan/templates-user` and pick it under Docker, Add Container, Template.

## CasaOS and ZimaOS

Import this [docker-compose.yml](https://github.com/Hariprashad-Ravikumar/Open-OverLeaf/blob/main/packaging/casaos/docker-compose.yml) as a custom app.

## After you install it

Open the page right away. The first account you create becomes the admin.

For problems and questions, use the [issues](https://github.com/Hariprashad-Ravikumar/Open-OverLeaf/issues) of the main project. The packages are tested there on Intel and ARM.

Open-OverLeaf is independent. It is not affiliated with or endorsed by Overleaf and shares no code with it.
