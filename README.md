# Juntos

App para la gestión de grupos de trabajo, familias, emigos...

Cada grupo usa **su propio Supabase** (plan gratuito), así que tus datos solo los ve tu grupo.

## Soy la primera persona del grupo, quién va a crearlo

1. **Descarga la app:** [app-release.apk](https://github.com/javimoli5/juntos/releases/latest/download/app-release.apk)
   Android te pedirá permiso para instalar desde el navegador: acéptalo.
2. **Crea un proyecto** en [supabase.com](https://supabase.com) (plan gratuito).
3. **Desactiva la confirmación por email:** *Authentication → Sign In / Providers → Email* → desactiva *Confirm email*.
4. **Crea las tablas:** abre *SQL Editor*, pega todo el contenido de [`supabase/schema.sql`](supabase/schema.sql) y pulsa *Run*.
5. **Copia tus claves:** en *Project Settings → API Keys* copia la **Project URL** y la **clave pública** (*anon* o *publishable*), en un editor de texto(bloc de notas
word...).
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
