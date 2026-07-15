# ContHor

Calculadora de horas de servicio por corte para tripulaciones de vuelo.

Permite registrar hasta 6 días de asignaciones (Nacional, América o Europa, cada
una con su tiempo de reporte), calcula el total de servicio del corte y lo
visualiza en una línea de tiempo por día.

## Características

- **PWA instalable**: funciona offline y se puede añadir a la pantalla de inicio en iOS/Android.
- **Persistencia local**: el corte en curso se guarda en el dispositivo (localStorage).
- **Cruce de medianoche**: los vuelos que aterrizan al día siguiente se calculan y grafican correctamente.
- Sin dependencias ni build: HTML/CSS/JS estático.

## Desarrollo

Abrir `index.html` en el navegador, o servir la carpeta:

```sh
npx serve .
```

## Despliegue

Desplegado en Vercel como sitio estático.
