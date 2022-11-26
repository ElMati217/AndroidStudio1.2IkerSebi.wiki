¡Bienvenido a la wiki!

Es importante saber que esta aplicación necesita un PostgreSQL instalado localmente en tu máquina host.
Ahora, al tenerlo instalado, las credenciales genéricas son:

**Usuario**: postgres
**Contraseña**: pan

Y se conecta a una base de datos específica llamada pruebas con una tabla llamada "tickets" y otra llamada "usuarios".
Para crear la estructura, el código es el siguiente:


-- Database: pruebas

-- DROP DATABASE IF EXISTS pruebas;

CREATE DATABASE pruebas
    WITH
    OWNER = postgres
    ENCODING = 'UTF8'
    LC_COLLATE = 'Spanish_Spain.1252'
    LC_CTYPE = 'Spanish_Spain.1252'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1
    IS_TEMPLATE = False;

-- Table: public.tickets

-- DROP TABLE IF EXISTS public.tickets;

CREATE TABLE IF NOT EXISTS public.tickets
(
    id integer NOT NULL GENERATED ALWAYS AS IDENTITY ( INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1 ),
    usuario character varying(50) COLLATE pg_catalog."default",
    elemento character varying(50) COLLATE pg_catalog."default",
    tipo_elemento character varying(50) COLLATE pg_catalog."default",
    ubicacion character varying(50) COLLATE pg_catalog."default",
    asunto character varying(100) COLLATE pg_catalog."default",
    cuerpo character varying(255) COLLATE pg_catalog."default",
    fecha character varying(50) COLLATE pg_catalog."default",
    activo boolean DEFAULT true,
    CONSTRAINT tickets_pkey PRIMARY KEY (id)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.tickets
    OWNER to postgres;

-- Table: public.usuarios

-- DROP TABLE IF EXISTS public.usuarios;

CREATE TABLE IF NOT EXISTS public.usuarios
(
    prueba1 character varying(50) COLLATE pg_catalog."default" NOT NULL,
    usuario character varying(50) COLLATE pg_catalog."default" NOT NULL,
    contra character varying(50) COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT usuarios_pkey PRIMARY KEY (usuario)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.usuarios
    OWNER to postgres;






No sé cómo explicarlo mejor, así que aquí está.