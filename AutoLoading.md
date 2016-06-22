# Needs
- Using Namespaces
- Avoid includes / requires...
- Specify dependencies

# Solution
- Using composer
- Composer works with composer.json objects, that are parsed when running composer install|update
- Then it creates an autoloader file dynamically under vendor/autoload.php.

- The problem with this is that when you install a new theme or plugin, you can do it via the admin interface, and it might not get through the composer routine again. That's why we looked for a way to interact with the loader.

## Proposed solution:
- Get autoLoader from dependency injection.
- Interact with the loader public methods like `addPsr4` for example to add some autoloading logic

Example:
`
	public function autoLoad(AutoLoader $loader){

		$pluginDir = plugin_dir_path( dirname( __FILE__ ) );
		$loader->addPsr4('WonderWp\\Plugin\\',array(
			$pluginDir . 'includes',
			$pluginDir . 'admin',
			$pluginDir . 'public',
		));

	}
`