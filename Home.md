# Data Base Query from TOL.

The 'Code' section in this repository contains the source code in TOL to make a query from TOL to a data base. Aditionally if the output meets the requeriments, a time serie can be generated from the query.

## General description of the code.

First we have to be sure that the data base that we are about to open is closed in order to avoid any eror for what we need the name of the ODBC we want to close. Then we have to open the data base and for that we need the name of the ODBC, an user and a valid password.

The next step is to introduce the query we want to execute on TOL as a text.

Then we need to know the query and a time cycle to generate the time serie.
