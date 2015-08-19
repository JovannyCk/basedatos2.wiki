CREATE TABLE tarjeta (
ID_tarjeta INTEGER,
NOMBRE VARCHAR2(120),
diacorte integer,
CONSTRAINT ID_tarjeta_PK PRIMARY KEY(ID_tarjeta));
/
CREATE TABLE gastos (
ID_gastos INTEGER,
ID_tarjeta INTEGER,
concepto VARCHAR2(120),
cantidad float,
fecha date,
CONSTRAINT ID_gastos_PK PRIMARY KEY(ID_gastos),
CONSTRAINT ID_tarjeta_FK FOREIGN KEY(ID_tarjeta)
REFERENCES tarjeta(ID_tarjeta));
/
create sequence sec_tarjeta
start with 1
increment by 1
nomaxvalue;

create sequence sec_gastos
start with 1
increment by 1
nomaxvalue;
/
create or replace PROCEDURE guardar_tarjeta(
my_id_tarjeta OUT INTEGER,
my_nombre IN VARCHAR2,
my_diacorte IN FLOAT)
AS
BEGIN 
SELECT sec_tarjeta.NEXTVAL INTO my_id_tarjeta FROM DUAL;
INSERT INTO tarjeta VALUES(
my_id_tarjeta,
my_nombre,
my_diacorte);
END;
/
create or replace PROCEDURE guardar_gastos(
MY_ID_GASTOS IN INTEGER,
MY_ID_TARJETA OUT INTEGER,
MY_CONCEPTO IN VARCHAR2,
MY_CANTIDAD IN VARCHAR2,
MY_FECHA IN INTEGER)AS
BEGIN 
SELECT SEC_GASTOS.NEXTVAL INTO MY_ID_GASTOS FROM DUAL;
INSERT INTO GASTOS VALUES(
MY_ID_GASTOS, 
MY_ID_TARJETA,
my_concepto,
my_cantidad,
my_fecha);
END;
/