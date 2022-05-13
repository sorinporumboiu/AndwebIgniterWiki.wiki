@version: 1.1

The S_Admin_Model model could extend the model class of an admin module.

The S_Admin_Model class extends CI_Model to inherit the usual Codeigniter model class.

S_Admin_Model brings the following methods:

* get_list($limit=100, $start=null)
* count_all()
* delete_row($table, $id_name, $id)


### get_list
For the listing of items functionality, the child model uses `get_query()` to construct the query that must interrogate the database with the items with eventual needed left joins with other tables, orders and filtered items.

This S_Admin_Model method runs the assigned query by the get_query() child model method with start and limit parameters. 
Then returns the query result.

### count_all
This S_Admin_Model method runs the assigned query by the get_query() child model method *without* start and limit parameters. 
Then returns the query number of rows.
This is useful for pagination construction.

### delete_row
This method is a generic method to delete the database record of the $table given name that matches a search of $id_name = $id where clause.

### toggle_field
Parameters: $table_name, $id, $id_name="id", $field_name="status"
This method is a generic method to toggle a tinyint field named $field_name from 0 to 1 or 1 to 0 of the database record of the $table given name that matches a search of $id_name = $id where clause.
Default values for id_name is 'id' and for field_name is 'status'.

Soon to be added:
delete_file
