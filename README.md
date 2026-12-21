# actividad21-3A · Sendas Libres

Sitio Jekyll con el tema **Chirpy** del ejercicio 3A de la Actividad 2.1.
Temática distinta a los ejercicios 1A y 2A: un club de senderismo, con
crónicas de rutas costeras, de bosque y de montaña.

- **Netlify (3A):** [https://actividad21-3a-bosco.netlify.app](https://actividad21-3a-bosco.netlify.app)
  Netlify compila desde la rama `main` con `bundle exec jekyll build`
  y publica `_site` (ver `netlify.toml`).
- **Compilar en local:**

  ```bash
  bundle install
  bundle exec jekyll build
  ```

## Ejercicio 3B · AWS

El enunciado pide publicar este sitio en AWS Amplify sin Git, subiendo el
ZIP de `_site` a un entorno `staging`. Amplify está bloqueado por los
permisos de alumno, así que se publica el sitio compilado en un bucket S3
con alojamiento web estático:

- **Bucket:** `iaw-actividad21-3b-perez-bosco`
- **URL:** http://iaw-actividad21-3b-perez-bosco.s3-website-us-east-1.amazonaws.com

Compilar y subir:

```bash
bundle install
bundle exec jekyll build --config _config.yml,_config.aws.yml
aws s3 sync _site/ s3://iaw-actividad21-3b-perez-bosco --delete
```
