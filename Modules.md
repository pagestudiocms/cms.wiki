Modules are the most complex form of an add-on. They can have their own database tables, backend control panels, css and JavaScript assets, and their own tags for use in templates.

- Installing a Module
- Creating a Module

## Installing a Module
To install a module simply add your module files in `<basepath>/application/modules/`. 
Then log in and go to **Dashboard/Addons/Modules**. There you will see a table listing all the modules available for activation/deactivation.

::note
    Core modules are not available for activation/deactivation. They are activated by default and should remain that way.
    
## Creating a Module
At the minimum you need to create a `details.php` file within the root of your module. That is the only required file you must have.

### Basic File Structure
```
<basepath>/application/modules/<your-module-folder>/assets/ [optional]
<basepath>/application/modules/<your-module-folder>/controllers/admin/index.php [optional]
<basepath>/application/modules/<your-module-folder>/controllers/happy_thoughts.php [optional]
<basepath>/application/modules/<your-module-folder>/helpers/ [optional]
<basepath>/application/modules/<your-module-folder>/libraries/ [optional]
<basepath>/application/modules/<your-module-folder>/models/<model-name>.php [optional]
<basepath>/application/modules/<your-module-folder>/views/index.php [optional]
<basepath>/application/modules/<your-module-folder>/details.php [required]
<basepath>/application/modules/<your-module-folder>/plugin.php [optional]
```

### Anatomy of The `details.php` File

This file contains all required information for your plugin to be installed, and uninstalled. Any database tables that need to be created can be done through this file. Though, all can be done via this file, you could use it to invoke other classes to perform additional actions, the possibilites are endless. Take a look at the following example, in it we will create a database table upon activation, and drop (delete) it upon deactivation.

```
<?php 
namespace Modules\<your-module-class-name>;
use \Module as Module;

(defined('BASEPATH')) OR exit('No direct script access allowed');

class Details extends Module
{
    public static function info()
    {
        return [
            'name'          => '<module-unique-name>', // e.g. `Better Calendar`
            'slug'          => '<module-unique-name>', // Lowercase, no spaces, dashes only, e.g. `better-calendar`
            'description'   => '',
            'version'       => '1.0',
            'addon_uri'     => 'http://<website>.com',
            'license'       => 'GPL2',
            'license_uri'   => '',
            'author'        => 'Your Name',
            'author_uri'    => 'http://<website>.com',
            'plugable'      => 1, // Not used...
            'is_core'       => 1, // Enables the module to be activated/deactivated... this should be 0
        ];
    }
    
    /**
     * Returns an array containing the module level menu items to be 
     * hooked into the admin menu
     * 
     * @return array
     */
    public static function admin_menu()
    {
        return array(
            [
                'label' => '<module-unique-name>',
                'url'   => '<module-unique-name>/method-one', // Resolves to http://<base-url>/sitemin/<module-unique-name>/method-one
                "menu_order" => 10.1, // Set the order priority of the menu...
                'class' => 'has-children', // Required for sub menus
                'sub'   => [
                    [
                        'label' => 'My Name',
                        'url'   => '<module-unique-name>/method-two',
                    ],
                ],
            ]
        );
    }
    
    /**
     * Static method that either returns or instantiates the object
     * 
     * @return object
     */
    public static function run()
    {
        if( ! isset(self::$_instance)) {
            self::$_instance = new Details();
        }
        
        return self::$_instance;
    }
    
    public function enable()
    {
        // Add code here
    }
    
    public function disable()
    {
        // Add code here
    }
    
    public function install()
	{
        extract($this->info());
		// Add data to table 
        $data = [
            'module_slug' => $slug,
            'module_name' => $name,
            'module_description' => $description,
            'module_version' => $version,
            'module_options' => '',
            'has_backend' => 1,
            'has_plugin' => 0,
            'has_widget' => 0,
            'is_core' => $is_core,
            'is_enabled' => 1,
            'is_required' => 1,
            // 'menu_order' => 0,
		];
        
        if ( ! $this->db->insert('modules', $data)) {
            return false;
        }
		return true;
	}
    
    public function uninstall()
	{
		// Delete database tables, settings, etc. here
		return false;
	}
}
```
