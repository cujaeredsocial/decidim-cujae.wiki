# Roadmap del Informe de Implementación y Decisiones: Marzo

> [!important]  
> Todo lo enumerado aquí se realizo en el servidor internacional proporcionado por Fermín Rivas (italia.mdialityc.com)

## 1. Despliegue con Imagen Nativa (Decidim 0.31.1 LTS)

En febrero, se acordó utilizar la imagen nativa de Decidim marcada como `lts` (`decidim/decidim:0.31.1`) para la primera prueba de la plataforma. Esto funcionó gracias a que utilizó una imagen de docker sencilla de desplegar.

## 2. Problemas sobre el código fuente

Pero al comenzar el desarrollo en el repositorio privado de Github con el fork de esa versión surgieron múltiples problemas:

- **Migraciones manuales**: Fue necesario intervenir manualmente en las tablas `decidim_forms_response` y `decidim_users` para agregar un campo faltante de `assigned_forms`.
- **Errores en el panel `/system`**: El sistema presentaba fallos de carga en los campos actualizados. La solución fue recrear la tabla y ejecutar las migraciones correspondientes (`db:create` y `db:migrate`).
- **Pérdida de datos de prueba**: Como consecuencia de las intervenciones, se perdieron los datos de prueba iniciales. Al comienzo se intentó una copia manual, pero las inconsistencias y la extensión de los esquemas de tablas retrasaron el proceso. Finalmente, se optó por eliminar la base de datos y recrear la información desde cero.

durante la ejecución de `assets:precompile` en produccion, ocurrió el siguiente error:

```
Webpacker can't find decidim_dev.css in
/app/public/decidim-packs/app/views/css
/app/public/decidim-packs/app/views/css/manifest.json
```

Se realizo una intervención manual para reparar la importación fallida, pero esto desencadenó una serie de errores consecutivos sin solución. Como alternativa funcional, se desplegó usando el comando `bin/dev` sin mayores problemas.

**Recursos consultados**:

- [Decidim Issue #16277](https://github.com/decidim/decidim/issues/16277)
- [Render Community Thread](https://community.render.com/t/webpacker-cant-find-the-manifest-json-file-in-production-environment/2159)
- [Decidim Barcelona Issue #489](https://github.com/AjuntamentdeBarcelona/decidim-barcelona/issues/489)
- [Decidim Issue #5405](https://github.com/decidim/decidim/issues/5405)

Semanas después, se lanzó la versión 0.31.2 y se decidió actualizar la instancia. Sin embargo, surgieron nuevos problemas de migraciones, que se resolvieron limpiando nuevamente la base de datos. La actualización no pudo completarse de manera estable.

## 3. Evaluación del Fork del Repositorio Original y Cambio de estrategia

Ante la inestabilidad, se exploraron otras ramas y commits:

- **Ramas**:
  - `develop` (inestable)
  - `release/0.31-stable`
  - `release/0.30-stable`
- **Commits específicos**:
  - [`14e8bd5`](https://github.com/decidim/decidim/commit/14e8bd5deb100766d8afaad0ba98f12fc5802e61)
  - [`d47201a`](https://github.com/decidim/decidim/commit/d47201a6e34314e9b4deaa6f054b1c8f97874d6b)
  - [`ed4d23c`](https://github.com/decidim/decidim/commit/ed4d23c283cb03d3423493aeb5a7860bc8f5bfa3)

Todos presentaron errores diversos relacionados con migraciones de Ruby que no se mencionarán en este documento debido a la extensión ([más información](./roadmap-decidim-fork.md`)). Como decisión interna, se descartó el enfoque de fork debido a su complejidad y falta de adopción en otras implementaciones de Decidim (Decidim Barcelona, Monterrey, Zurish, Diba... Ninguna utiliza el fork de decidim)

Se investigaron otras instancias exitosas de Decidim en GitHub, todas las cuales siguen el enfoque oficial: iniciar con un proyecto limpio basado en la gema de Decidim, incorporando solo los módulos necesarios.

**Referencias investigadas**:

- [Decidim Barcelona](https://github.com/AjuntamentdeBarcelona/decidim-barcelona)
- [Decidim Monterrey](https://github.com/CodeandoMexico/decidim-monterrey)
- [Decidim Zurich](https://github.com/rossriserose/DECIDIM-ZUERICH)
- [Decidim Helsinki](https://github.com/City-of-Helsinki/decidim-helsinki)

## 4. Problemas de Versión y Documentación

Se identificaron inconsistencias críticas en la documentación oficial:

- La versión 0.31 se encuentra en fase beta, pero al instalar la gema con `ruby:3.3.4`, se instala la última versión (0.31.3), que presenta problemas.
- Con `ruby:4.0`, se instala Decidim 0.28.x, una versión no mantenida (`Not maintained`).

Se logró un despliegue sin errores aparentes con la versión **0.30.5**. Sin embargo, al intentar acceder a `/system/organizations/1/edit`, se presentó el siguiente error:

```
ActiveSupport::MessageEncryptor::InvalidMessage in Decidim::System::Organizations#edit

Showing /usr/local/bundle/gems/decidim-system-0.30.5/app/views/decidim/system/organizations/_smtp_settings.html.erb where line #10 raised:

Extracted source (around line #57):

          end
          error = as.new(error.to_s) if as
          raise error
        end

        def use_message_serializer_for_metadata?

Trace of template inclusion: #<ActionView::Template /usr/local/bundle/gems/decidim-system-0.30.5/app/views/decidim/system/organizations/_advanced_settings.html.erb locals=["f"]>, #<ActionView::Template /usr/local/bundle/gems/decidim-system-0.30.5/app/views/decidim/system/organizations/edit.html.erb locals=[]>

Rails.root: /app
Application Trace | Framework Trace | Full Trace
activesupport (7.2.2.2) lib/active_support/messages/codec.rb:57:in `catch_and_raise'
activesupport (7.2.2.2) lib/active_support/message_encryptor.rb:242:in `decrypt_and_verify'
decidim-core (0.30.5) lib/decidim/attribute_encryptor.rb:18:in `decrypt'
decidim-system (0.30.5) app/forms/decidim/system/base_organization_form.rb:91:in `password'
ransack (4.2.1) lib/ransack/helpers/form_builder.rb:14:in `value'
actionview (7.2.2.2) lib/action_view/helpers/tags/base.rb:54:in `value_before_type_cast'
actionview (7.2.2.2) lib/action_view/helpers/tags/text_field.rb:15:in `block in render'
actionview (7.2.2.2) lib/action_view/helpers/tags/text_field.rb:15:in `fetch' actionview (7.2.2.2) lib/action_view/helpers/tags/text_field.rb:15:in `render'
actionview (7.2.2.2) lib/action_view/helpers/form_helper.rb:1176:in `text_field'
actionview (7.2.2.2) lib/action_view/helpers/form_helper.rb:2022:in `public_send'
actionview (7.2.2.2) lib/action_view/helpers/form_helper.rb:2022:in `text_field'
```

El error está relacionado con el cifrado de atributos, pero se descartó que el problema era la `master.key` .

## 5. Implementación del Módulo de Autenticación LDAP

> [!important]
> Se mantiene el uso de la versión

### 5.1 Desarrollo Manual

Se intentó inicialmente utilizar el módulo [`decidim-ldap`](https://github.com/DiputacioBarcelona/decidim-diba/tree/master/decidim-ldap) desarrollado por la Diputació de Barcelona. Al ejecutar las migraciones de este módulo, se detectó una incompatibilidad total debido a que el módulo está desarrollado sobre una rama alternativa del núcleo de Decidim (`tiptap-image-links_0.29` del repositorio `PopulateTools/decidim`), que presenta diferencias estructurales significativas con respecto al código base oficial.

Ante la incompatibilidad, se optó por desarrollar un módulo propio (`decidim-auth_ldap`) siguiendo un flujo de trabajo independiente basado en la sobreescritura controlada de componentes del núcleo.

### 5.2 Entorno de Pruebas

Para facilitar el desarrollo sin depender del servidor LDAP institucional de la CUJAE (es uno de los bloqueos existentes y aún no disponible), se creó un repositorio auxiliar [`rodnye/ldap-sampler`](https://github.com/rodnye/ldap-sampler) con integración Docker. Este entorno permitió simular la estructura de directorios y grupos esperada, agilizando el ciclo de desarrollo y depuración.

### 5.3 Desarrollo del Módulo `decidim-cuaje'ldap'`

Se siguieron los siguientes pasos para la construcción del módulo:

1.  **Sobrescritura de Controladores y Vistas**: Se clonaron desde `decidim-core` los controladores y vistas relacionados con la autenticación (`registrations`, `sessions`, `passwords`) hacia el nuevo módulo
2.  **Configuración del Adaptador LDAP**: Se implementó la lógica de conexión utilizando la gema `net-ldap`. Se parametrizaron las siguientes variables de entorno para la configuración dinámica:
    - `LDAP_HOST`, `LDAP_PORT`
    - `LDAP_BASE_DN`: Directorio base para la búsqueda de usuarios.
    - `LDAP_UID`: Atributo utilizado para el login (ej. `uid`, `cn`)
3.  **Mapeo de Atributos de Usuario**: Se desarrolló un servicio de mapeo para sincronizar los datos del usuario desde el directorio LDAP hacia la base de datos. Se mapearon atributos como `mail`, `cn`, `sn`.
4.  **Lógica de Asignación de Roles**: Basándose en la información proporcionada en la [wiki del proyecto](https://redmine.mdialityc.com/projects/decidim/wiki/Priorizaci%C3%B3n_de_Obras_de_Mantenimiento#Configuraci%C3%B3n-LDAP-para-miembros-del-consejo-universitario-CUJAE), se implementó la lógica de asignación de roles. La configuración final incorporada en el módulo fue:

    ```yaml
    ldap_groups:
      - 'cn=consejo_universitario,ou=groups,dc=cujae,dc=edu,dc=cu'

    role_mapping:
      'rector': 'admin'
      'vicerrector': 'admin'
      'decano': 'moderator'
      'secretario_general': 'secretary'

    permissions:
      'admin_super': [view, create, edit, delete, publish, manage_users]
      'secretary': [view, create, edit, publish, export_results]
      'moderator': [view, create, comment, vote_weight_2x]
      'participant': [view, comment, vote_weight_1x]
    ```

> [!note]
> La configuración de permisos y mapeo se basó en la información de la wiki, que sirvió como punto de partida inicial aunque no contenía detalles técnicos del servidor LDAP real (pendiente de consultar con Rivas)

Se modificó el flujo de registro para que los usuarios que no existen en Decidim sean creados automáticamente tras una autenticación LDAP exitosa, asignándoles el rol base de `participant`.