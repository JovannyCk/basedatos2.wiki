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
