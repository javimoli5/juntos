# Juntos

App para la gestión de grupos de trabajo, familias, amigos...

Cada grupo usa **su propio Supabase** (plan gratuito), así que tus datos solo los ve tu grupo.

## Soy la primera persona del grupo, quién va a crearlo

1. **Descarga la app:** [app-release.apk](https://github.com/javimoli5/juntos/releases/latest/download/app-release.apk)
   Android te pedirá permiso para instalar desde el navegador: acéptalo.
2. **Crea un proyecto** en [supabase.com](https://supabase.com) (plan gratuito).
3. **Desactiva la confirmación por email:** *Authentication → Sign In / Providers → Email* → desactiva *Confirm email*.
4. **Crea las tablas:** abre *SQL Editor*, pega todo el contenido de [`supabase/schema.sql`](supabase/schema.sql) y pulsa *Run* > *RUN and Enable RSL*.
5. **Copia tus claves:**
   - **Project URL** (empieza por `https://` y acaba en `.supabase.co`): pulsa el botón **Connect** de arriba del todo en el dashboard, o ve a *Project Settings → Data API*.
     **IMPORTANTÍSIMO:** la project URL tiene que acabar si o si en .supabase.co. Si detras tiene algo como "rest/v1/" o parecido, no se copia, se copia la URL
     hasta el **'.supabase.co'**
   - **Clave pública** (empieza por `sb_publishable_`): *Project Settings → API Keys*.
   ⚠️ Nunca uses la clave `secret` (`sb_secret_...`) ni la `service_role`.
   ⚠️ Nunca uses la clave `service_role` ni la `secret`.
6. **Abre Juntos**, pega la URL y la clave, pulsa *Guardar* y crea tu usuario.
7. Pulsa **Invitar** en el menú principal para mandar la invitación y que se pueda unir quien tenga el enlace.

## Me han invitado a un grupo

1. Instala la APK del mensaje de invitación.
2. Abre el enlace `juntos://...` del mensaje. Si no se abre, cópialo, abre la app y pégalo en *Pegar invitación*.
3. Crea tu usuario y listo.

## Importante

- Quien reciba tu invitación puede crear una cuenta en tu Supabase. Compártela solo con quien quieras.
- Cuando tu grupo esté completo, puedes cerrar los registros: *Authentication → Sign In / Providers → desactiva "Allow new users to sign up"*. 
De esta manera haces que ya nadie más pueda unirse a tu grupo.
