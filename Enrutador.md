# Configurar las rutas

Lo primero que vamos hacer es crear las rutas que necesitamos.

Aqui lo que vamos hacer es crear por un lado un fichero (*app.routes.ts*), donde se configuraran todas las rutas de nuestro proyecto. Y por otro lado indicar como las cargamos

## Configuramos las rutas.

En nuestro ejemplo vamos a configurar el cuestionario y acceder a las preguntas de la oposición. 

Para lo cual vamos a crear un fichero **app.routes.ts**, donde pondremos las configuraciones de las siguientes rutas. 
* Entrara la aplicación al cuestionario.
* Acceder a las preguntas de la oposición.

``` typescript
import {provideRouter,RouterConfig} from "@angular/router"
import {PreguntasOposicionComponent} from './preguntas-oposicion/preguntas-oposicion.component'
import {CuestionarioComponent} from './cuestionario/cuestionario.component'
const rutas : RouterConfig =[
    {path:'',component:CuestionarioComponent},
    {path:'preguntas',component:PreguntasOposicionComponent}
];

export const appRouterProviders = [
    provideRouter(rutas)
];
```

> Aqui es donde iremos poniendo las diferentes rutas.

> Si no definimos la ruta '', nos dara un error al arrancar al menos en la versión rc.4.

## Cargar las rutas en angular 2

En este apartado es un configuración, donde cargaremos los datos en angular 2.

```typescrpt


import { bootstrap } from '@angular/platform-browser-dynamic';
import { enableProdMode } from '@angular/core';
import { AppComponent, environment } from './app/';
import {appRouterProviders} from './app/app.routes'


if (environment.production) {
  enableProdMode();
}

bootstrap(AppComponent,[appRouterProviders]);
```
## Indicar la región de pantalla 

En nuestro caso lo vamos hacer en la región de pantalla

```html
<md-toolbar color="primary">

  <span>{{title}}</span>
</md-toolbar>

<router-outlet></router-outlet>
``` 