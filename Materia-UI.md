# 1. Iconos: _función IconSvg_
> [!TIP]
> Es una función personalizada o biblioteca de iconos en formato SVG. Este componente incluye una lista de iconos definidos para la interfaz de usuario (UI)  de Do-Events-App.


## 1.1. Parámetros:
| Parámetro | Descripción |
| ------------- | ------------- |
| **_theme_** |Determina el icono a visualizar en la UI por ejemplo `<IconSvg theme="Facebook" />` --> retorna el icono de Facebook |
| **_IconColor_**| Especifica el color de un Icono a visualizar en la UI ejemplo `<IconSvg theme="Icon_Wall" IconColor="Icon_Wall" />"` --> retorna el icono Wall en color negro|
| **_Icon_Height_** | Altura del icono ejemplo `<IconSvg theme="Icon_Wall" IconColor="Icon_Wall" Icon_Height= 25 Icon_width= 25 />` --> Se debe usar esta propiedad en conjunto con Icon_width | 
| **_Icon_width_** | Acho del icono ejemplo `<IconSvg theme="Icon_Wall" IconColor="Icon_Wall" Icon_Height= 25 Icon_width= 25 />` --> Se debe usar esta propiedad en conjunto con Icon_Height| 

> [!IMPORTANT]
> Actualmente Existen dos Liberia de iconos en assets **IconSvg** y **LogoSvg**, se debe migrar los iconos de LogoSvg a IconSvg quitando la máscara inicial del Svg. Así mismo es importante verificar que propiedades están disponibles para cada icono por ejemplo la propiedad  Icon_Height no esta habilitada en para todos iconos. 


## Importar componente:
```js
import IconSvg from "../../components/assets/IconSvg";

```
* _**Usar IconosSVG:**_ Una vez importe el componente para  visualizar un Icono debe llamar la función e indicar la propiedad `tema = "Nombre del icono que desea visualisar"`. Si lo requiere puede especificar el color o tamaño del icono. **_"Verificar que propiedades están disponibles de acuerdo con el `theme` selecionado" _** 

```js
  <IconSvg theme="LogoSvg" />
```

----