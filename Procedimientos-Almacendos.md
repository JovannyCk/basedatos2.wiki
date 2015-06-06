--drop table direccion; --Borrar tabla

CREATE TABLE direccion(
id_direccion INTEGER,
id_usuario1 INTEGER,
calle VARCHAR2(180),
numero INTEGER,
colonia VARCHAR2(250),
municipio VARCHAR2(180),
cp INTEGER,
CONSTRAINT PK_ID_direccion1 PRIMARY KEY(ID_direccion),
CONSTRAINT id_usuario1_fk1 FOREIGN KEY (id_usuario1) REFERENCES usuario1(id_usuario1));



create sequence sec_direccion
start with 1
increment by 1
nomaxvalue;

create or replace procedure guardad_direccion(
my_id_direccion out integer,
my_id_usuario1 out integer,
my_calle in varchar2,
my_numero in varchar2,
my_colonia in varchar2,
my_municipio in varchar2,
my_cp in integer)
as
begin
select sec_dirreccion.nextval into my_id_direccion from dual;
insert into direccion values(my_id_direccion,my_calle,my_numero,my_colonia,my_municipio,my_cp);
end;