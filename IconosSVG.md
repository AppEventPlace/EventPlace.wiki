> [!TIP]
> Es una función personalizada o biblioteca de iconos en formato SVG. Este componente incluye una lista de iconos definidos para la interfaz de usuario (UI)  de Do-Events-App.

## Parámetros:
| Parámetro | Descripción |
| ------------- | ------------- |
| **_theme_** |Determina el icono a visualizar en la UI por ejemplo `<IconSvg theme="Facebook" />` --> retorna el icono de Facebook |
| **_IconColor_**| Especifica el color de un Icono a visualizar en la UI ejemplo `<IconSvg theme="Icon_Wall" IconColor="Icon_Wall" />"` --> retorna el icono Wall en color negro|
| **_Icon_Height_** | Altura del icono ejemplo `<IconSvg theme="Icon_Wall" IconColor="Icon_Wall" Icon_Height= 25 Icon_width= 25 />` --> Se debe usar esta propiedad en conjunto con Icon_width | 
| **_Icon_width_** | Acho del icono ejemplo `<IconSvg theme="Icon_Wall" IconColor="Icon_Wall" Icon_Height= 25 Icon_width= 25 />` --> Se debe usar esta propiedad en conjunto con Icon_Height| 



## Importar componente:
```js
import IconSvg from "../../components/assets/IconSvg";

```
* _**Usar IconosSVG:**_ Una vez importe el componente para  visualizar un Icono debe llamar la función e indicar la propiedad `tema = "Nombre del icono que desea visualisar"`

```js
  <IconSvg theme="LogoSvg" />
```


