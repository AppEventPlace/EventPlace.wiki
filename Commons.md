# Estilos comunes (CommonStyles)

> [!TIP]
> Es un conjunto de estilos comunes que determina márgenes, colores, formatos de texto, entre otros aspectos de diseño, que se usan de manera reiterada. El objetivo de este componente es estandarizar el diseño y las propiedades de los componentes comunes, para obtener una forma sencilla y adaptativa de diseño a lo largo del tiempo.


# 1. Colors

El objeto Colors es una lista definida con los atributos de color establecidos para Do Event App.
De acuerdo a las necesidades ajustar el objeto de color para agregar nuevos atributos, teniendo en cuenta el diseño establecido en Figma.

```js
export const Colors = {
  Primary: "#F4F5FE",
  TexColor: "#0F172A",
  Placeholder: "#72767A",
  Line: "#A1A5A9",
  FondoPressed: "#E3E2FC",
  // --> NightBlue
  NightBlue_200: "#E9EAFE",
  NightBlue_300: "#D0D4FC",
  NightBlue_400: "#B5BBFB",
  NightBlue_500: "#949DF9",
  NightBlue_600: "#6979F8",
  NightBlue_700: "#5E6CDE",
  NightBlue_800: "#515EC0",

  // --> Azul
  Azul_Facebook: "#1877F2",
  .
  .
  .
  // --> {Agregar paleta de colores según se requiera}
};
```

> [!IMPORTANT]
> **_Recomendación:_** Validar que cada propiedad de color sea única e irrepetible, el objetivo es evitar la redundancia en declaraciones con el mismo atributo de color. 

## 1.1. Importar lista de colores:


```js
import {Colors} from "../../components/CommonStyles/CommonStyles";
```


## 1.2. Usar Colors -> CommonStyles
Después de importar este atributo puede invocar la lista de colores, especificando la propiedad de color que desea utilizar, por ejemplo `Colors.Primary`.


```js
<SafeAreaView
  style={[styles.AreaView, { backgroundColor: Colors.Primary }]}
/>
```
Para el ejemplo se define el color de fondo para el área segura _**"SafeAreaView"**_ de un dispositivo móvil `Primary = "#F4F5FE"`.


-----


# 2. Tamaño de texto: FontSizes

El objeto FontSizes es una lista definida con los atributos tamaño de texto definidos para Do Event App.
De acuerdo a las necesidades ajustar el objeto **_FontSizes_** para agregar nuevos atributos, teniendo en cuenta el diseño establecido en Figma.

```js
export const FontSizes = {
  extrasmall: 10,
  // Small
  small: 12,
  small_13: 13,
  small_14: 14,
  small_15: 15,
  // Medium
  medium: 16,
  medium_17: 17,
  medium_18: 18,
  medium_19: 19,
  // Large
  large: 20,
  .
  .
  .
  // --> {Agregar paleta de colores según se requiera}
};
```


> [!IMPORTANT]
> **_Recomendación:_** Validar que cada propiedad de tamaño para el texto sea única e irrepetible, el objetivo es evitar la redundancia en declaraciones con el mismo atributo de tamaño. 

## 2.1. Importar lista de colores:


```js
import { Colors, FontSizes } from "./CommonStyles";
```


### 2.2. Usar FontSizes -> CommonStyles
Después de importar este atributo de tamaño, es necesario especificar la propiedad desea utilizar, por ejemplo `extraLarge`.


```js
  Heding_H5: {
    fontWeight: "700",
    fontSize: FontSizes.extraLarge,
    lineHeight: 29,
    color: Colors.NightBlue_800,
    letterSpacing: 0.01,
  }
```
Usar FontSizes  para crear los estilos de texto en **_CommonTextStyles_**, se recomienda tener presente el diseño en Figma antes de crear un modelo o estilo de texto.

-----

# 3. CommonStyles

Es objeto de estilos comunes que determina márgenes, colores, formatos de texto, entre otros aspectos de diseño. Depende  **_FontSizes y Colors_** para crear patrones de diseño estandarizados. 

```js
const CommonStyles = StyleSheet.create({
  // --> Estilo definido para <SafeAreaView>
  AreaView: {
    flex: 1,
    paddingTop: 30,
  },

  // --> Estilo definido para <ScrollView>
  ScrollView: {
    flex: 1,
    width: "100%",
  },

  // --> Contenedro principal
  FullContainer: {
    backgroundColor: Colors.Primary,
    width: "100%",
    maxWidth: 800, //Esto evita que tome toda la pantalla
    alignSelf: "center",
    paddingHorizontal: 16,
  },
  // --> Contenedor Flexible de fondo blanco (Alto y ancho adaptativo)
  container: {
    rowGap: 24,
    width: "100%",
    alignSelf: "center",
    alignItems: "center",
    paddingHorizontal: 16,
    paddingVertical: 24,
    backgroundColor: Colors.Blanco,
    // Android
    elevation: 5,
    // iOS
    shadowColor: "#000", // -->  Sombra
    shadowOffset: {
      width: 0,
      height: 3,
    },
    shadowOpacity: 0.27,
    shadowRadius: 4.65,
    borderRadius: 12,
  },
  .
  .
  .
  // --> {Agregar paleta de colores según se requiera}
});

export default CommonStyles;
```

> [!IMPORTANT]
> **_Recomendación:_** Evitar la redundancia en declaraciones de patrones de diseño, el propósito es tener una estructura flexible, estandarizada y de uso reiterado. 

## 3.1. Importar lista de colores:


```js
// --> Importar estilos comunes
import CommonStyles, {
  Colors,
  TexColor,
} from "../../components/CommonStyles/CommonStyles";
```


### 3.2. Usar CommonStyles -> CommonStyles
Después de importar esta función, puede llamar los patrones de diseño requeridos para IU, Ejemplo:


```js
<SafeAreaView
      style={[styles.AreaView, { backgroundColor: Colors.Primary }]}>
      <View style={styles.LogoContainer}>
        <IconSvg theme="LogoSvg" />
      </View>
      <View style={styles.Container}>
        <View style={[CommonStyles.SubContainer, { height: 79 }]}>
          <Text style={CommonStyles.TexContainer}>Correo electrónico</Text>
          <TextInput
            placeholder="Ingresa tu correo electrónico"
            style={CommonStyles.TexInput}
          />
        </View>
        .
        .
        .
 </SafeAreaView>
```
CommonStyles proporciona un conjunto de patrones. Simplemente debe invocar el estilo requerido. De esta manera se evita tener que definir cada uno de los atributos de forma particular y reiterada. Cualquier ajuste en los patrones de diseño, se vera reflejado en todas las importaciones. 

-----


# 4. Estilos o patrones de texto CommonTextStyles

Es objeto de estilos comunes que determina márgenes, colores, formatos de texto, entre otros aspectos de diseño. Depende  **_FontSizes y Colors_** para crear patrones de diseño estandarizados. 

```js
const CommonStyles = StyleSheet.create({
  // --> Estilo definido para <SafeAreaView>
  AreaView: {
    flex: 1,
    paddingTop: 30,
  },

  // --> Estilo definido para <ScrollView>
  ScrollView: {
    flex: 1,
    width: "100%",
  },

  // --> Contenedro principal
  FullContainer: {
    backgroundColor: Colors.Primary,
    width: "100%",
    maxWidth: 800, //Esto evita que tome toda la pantalla
    alignSelf: "center",
    paddingHorizontal: 16,
  },
  // --> Contenedor Flexible de fondo blanco (Alto y ancho adaptativo)
  container: {
    rowGap: 24,
    width: "100%",
    alignSelf: "center",
    alignItems: "center",
    paddingHorizontal: 16,
    paddingVertical: 24,
    backgroundColor: Colors.Blanco,
    // Android
    elevation: 5,
    // iOS
    shadowColor: "#000", // -->  Sombra
    shadowOffset: {
      width: 0,
      height: 3,
    },
    shadowOpacity: 0.27,
    shadowRadius: 4.65,
    borderRadius: 12,
  },
  .
  .
  .
  // --> {Agregar paleta de colores según se requiera}
});

export default CommonStyles;
```

> [!IMPORTANT]
> **_Recomendación:_** Evitar la redundancia en declaraciones de patrones de diseño, el propósito es tener una estructura flexible, estandarizada y de uso reiterado. 

## 4.1. Importar lista de colores:


```js
// --> Importar estilos comunes
import CommonStyles, {
  Colors,
  TexColor,
} from "../../components/CommonStyles/CommonStyles";
```


### 4.2. Usar CommonStyles -> CommonStyles
Después de importar esta función, puede llamar los patrones de diseño requeridos para IU, Ejemplo:


```js
<SafeAreaView
      style={[styles.AreaView, { backgroundColor: Colors.Primary }]}>
      <View style={styles.LogoContainer}>
        <IconSvg theme="LogoSvg" />
      </View>
      <View style={styles.Container}>
        <View style={[CommonStyles.SubContainer, { height: 79 }]}>
          <Text style={CommonStyles.TexContainer}>Correo electrónico</Text>
          <TextInput
            placeholder="Ingresa tu correo electrónico"
            style={CommonStyles.TexInput}
          />
        </View>
        .
        .
        .
 </SafeAreaView>
```
CommonStyles proporciona un conjunto de patrones. Simplemente debe invocar el estilo requerido. De esta manera se evita tener que definir cada uno de los atributos de forma particular y reiterada. Cualquier ajuste en los patrones de diseño, se vera reflejado en todas las importaciones. 

-----