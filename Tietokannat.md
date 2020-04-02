### Roolit
## Excel-käyttäjä

```
-- Role: exceluser
-- DROP ROLE exceluser;

CREATE ROLE exceluser WITH
  LOGIN
  NOSUPERUSER
  INHERIT
  NOCREATEDB
  NOCREATEROLE
  NOREPLICATION
  ENCRYPTED PASSWORD 'md5a01d83ba4164f9c5567e96dcdbd5aff7';

COMMENT ON ROLE exceluser IS 'käyttäjätunnus Excel-yhteyksiä varten';


```
## GIS-user
```
-- Role: gisuser
-- DROP ROLE gisuser;

CREATE ROLE gisuser WITH
  LOGIN
  NOSUPERUSER
  INHERIT
  CREATEDB
  NOCREATEROLE
  NOREPLICATION
  ENCRYPTED PASSWORD 'md5a2cdc452f33c917b21e6b049cd5f740c';

COMMENT ON ROLE gisuser IS 'Paikkatieto-ohjelmille tarkoitettu käyttäjätunnus.';
```

## Työajanseuranta

```

-- Table: public.henkilo

-- DROP TABLE public.henkilo;

CREATE TABLE public.henkilo
(
    henkiloid integer NOT NULL DEFAULT nextval('henkilo_henkiloid_seq'::regclass),
    etumini character varying(20) COLLATE pg_catalog."default" NOT NULL,
    sukunimi character varying(30) COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT henkilo_pkey PRIMARY KEY (henkiloid)
)
WITH (
    OIDS = FALSE
)
TABLESPACE pg_default;

ALTER TABLE public.henkilo
    OWNER to postgres;

GRANT SELECT ON TABLE public.henkilo TO exceluser;

GRANT ALL ON TABLE public.henkilo TO postgres;

COMMENT ON TABLE public.henkilo
    IS 'Työntekijöiden henkilötiedot';

```