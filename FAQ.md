**How can I display a custom menu item field in the front-end?**

Menu items in the database are stored the same way as regular posts. Therefore, fields set to menu items use the same operation logic as posts. You don't have to use any additional functions or third-party parameters. However, since the output of menu items is often implemented outside the WordPress loop, you must specify the menu item ID (i.e. $item->ID, not $item->object_id) as the second parameter of the function get_field (or the_field etc.).



**Can I add fields to a certain menu only?**

Yes, when you select the location while creating a group of fields, you can select one (or more, using the logic of the rules) from the existing WordPress menus on your website. Fields are added to all existing menus by default.