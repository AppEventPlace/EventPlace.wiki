# 1. Iconos: _función IconSvg_
> [!TIP]
> Es una función personalizada o biblioteca de iconos en formato SVG. Este componente incluye una lista de iconos definidos para la interfaz de usuario (UI)  de Do-Events-App.


## Parámetros:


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
## Usar IconosSVG
Una vez importe el componente para  visualizar un Icono debe llamar la función e indicar la propiedad `tema = "Nombre del icono que desea visualisar"`. Si lo requiere puede especificar el color o tamaño del icono. **_"Verificar que propiedades están disponibles de acuerdo con el `theme` selecionado"_** 


```js
  <IconSvg theme="LogoSvg" />
```

----

# 2. Botón o Pressable : _función Button_
> [!TIP]
> Componente diseñado para renderizar botones de forma predeterminada conforme al estilo definido para la interfaz de usuario (UI).

## Parámetros:


| Parámetro | Descripción |
| ------------- | ------------- |
| **_theme_** | Determina el estilo de botón que se desee usar ejemplo  `<Button theme="StyleBoton_1"/>` --> retorna un botón con el estilo definido para el tema **_StyleBoton_1_** "Botón principal". | 
| **_label_** | Define el Texto o titulo presente en el botón ejemplo `<Button label="Crear cuenta" theme="StyleBoton_1"/>` --> retorna un botón con el estilo definido para el tema **_StyleBoton_1_** "Botón principal" con el texto _**Crear cuenta**_. | 
| **_color_** |	Define el color de fondo ejemplo `<Button label="Crear cuenta" color={Color_Button.Secondary} theme="StyleBoton_1"} />` --> Retorna las propiedaes definidas con anterioridad y adiciona un color de fondo `Color_Button.Secondar={ Primary: "#F4F5FE"}`.|
| **_onPress_** | Acción  al oprimir el botón ejemplo <`Button label="Crear cuenta" color={Color_Button.Secondary} theme="StyleBoton_1" onPress={() => navigation.navigate("CreateAccount")} />` --> Al presionar el botón `onPress` se ejecuta la acción para navegar entre patallas.|
| **_Icon_** | Nombre del Icono a mostrar dentro del botón (Usar [IconSvg](https://github.com/AppEventPlace/EventPlace/wiki/Materia-UI#1-iconos-funci%C3%B3n-iconsvg)) ejemplo` <Boton theme="IconPressable" Icon="Google" color="#FFFFFF" /> ` --> Crea un botón con el icono de **_Gogle_ ** y de termina el dolor de fondo **_banco_**. |
| **_disabled_** | Estado del botón true = activo o false = inactivo |


> [!IMPORTANT]
> Actualmente Existen dos Liberáis para invocar botones **Button**, por esta razon es necesario unificar las librerías y verificar que propiedades están disponibles para theme. 


## Importar componente:
```js
import Button from "../../components/CommonComponents/Button";
```
## Usar Button 
Una vez importe el componente para  visualizar el botón de acuerdo con estilo definido, debe llamar la función e indicar la propiedad `tema = "Nombre del estilo para el boton"`. Si lo requiere puede especificar el color o  cualquier otra propiedad **_"Verificar que Props están disponibles para el estilo definido `theme`** 

**_Nota_**: _Button abarca el 100% del acho y alto definido para el contenedor principal. Si requiere ajustar la perspectiva es necesario incorporar un `<View style={"dimensiones del botón"}>`,_
```js
<View style={CommonStyles.BotonContainer_1}>
  <Button
    label="Crear cuenta"
    color={Color_Button.Secondary}
    theme="StyleBoton_1"
    onPress={() => navigation.navigate("CreateAccount")}
  />
</View>;
```

----