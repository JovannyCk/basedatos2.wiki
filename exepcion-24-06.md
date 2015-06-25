CREATE TABLE facil (nombre varchar2 (120), edad integer);

--Agregaremos un prodecimiento para guardar en la tabla facil
--impondremos una regla que impida registrar a un menor de edad 

create or replace procedure guardar_facil(my_nombre in varchar2, my_edad in integer)
as
begin
if my_edad < 18 then
raise_application_error(-20001, 'Lo sineto chamaco perverso, no puedes registrarte');
end if;
dbms_output.put_line('Ususario mayor de edad guardado ');
insert into facil guardar_facil values (my_nombre, my_edad);
end;

set serveroutput on;
--invocamos el procedimiento guardar_facil
begin
guardar_facil('juan',12);
end;


--En la tabla avion en el ejercicio inicial indicamos que todos los aviones
--deben tener 200 asientos. Modificar el procedimiento para guardar-avion de 
-- tal manera que impida guardar un avion que enga mas de 200 asientos

create or replace procedure guardar_avion(
my_id_avion out integer, my_id_aerolinia in integer,
my_asientos in integer)
as
begin
if my_asientos > 200 then 
raise_application_error(-20001,'Ningun avion puede llevar mas de 200 pasajeros');
end if;
select sec_avion.nextval into my_id_avion from dual;
insert into avion values(my_id_avion, my_id_aerolinia, my_asientos);
end;
/
  

