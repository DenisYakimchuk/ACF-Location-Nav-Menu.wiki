**How can I display a custom menu item field in the front-end?**

Menu items in the database are stored the same way as regular posts. Therefore, fields set to menu items use the same operation logic as posts. You don't have to use any additional functions or third-party parameters. However, since the output of menu items is often implemented outside the WordPress loop, you must specify the menu item ID (i.e. $item->ID, not $item->object_id) as the second parameter of the function get_field (or the_field etc.).


**Can I add fields to a certain menu only?**

Yes, when you select the location while creating a group of fields, you can select one (or more, using the logic of the rules) from the existing WordPress menus on your website. Fields are added to all existing menus by default.


**Is there a way to add fields only for specific level of menu items?**

Yes. In v. 1.1 was added a new feature which allows you to set fields visibility for different levels. You can set only one level for one group of fields. This feature will shows up in sidebar of fields group screen after you choose Nav Menu as Location rule.


**Can I add fields only to a specific menu item?**

Actually no, because the group of fields is attached to a specific menu by its ID, but not to a specific menu item. If you don't need to get fields of some items - just leave this fields blanc.