#Instalar angular 2 material

```
npm install --save @angular2-material/core @angular2-material/button @angular2-material/card
```
>Ojo este modulo tiene otras dependencias

Añadimos, la depedencia.

*angular-cli-build.js*
```
'@angular2-material/**/*'
```

Configuramos los paquetes:

system-config.ts
``` typescript
/***********************************************************************************************
 * User Configuration.
 **********************************************************************************************/
/** Map relative paths to URLs. */
const map: any = {
  '@angular2-material': 'vendor/@angular2-material'
};

/** User packages configuration. */
const packages: any = {
};


// put the names of any of your Material components here
const materialPkgs:string[] = [
'core',
'button',
'card',
];

materialPkgs.forEach((pkg) => {
  packages[`@angular2-material/${pkg}`] = {main: `${pkg}.js`};
});
```

# Instalar el componente de checkBox.

Lo primero que hacemos es instalarlo.
```
npm install --save @angular2-material/checkbox 
```

Ponemos la dependencia.
```typescript
const materialPkgs:string[] = [
'core',
'button',
'card',
'checkbox'
];
```