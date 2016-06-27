# Needs
- Using Namespaces
- Avoid includes / requires...
- Specify dependencies

# Proposal
- Using composer
- Composer works with composer.json objects, that are parsed when running composer install|update
- Then it creates an autoloader file dynamically under vendor/autoload.php.

- The problem with this is that when you install a new theme or plugin, you can do it via the admin interface, and it might not get through the composer routine again. That's why we looked for a way to interact with the loader.

## Proposed solution 1:
- Get autoLoader from dependency injection.
- Interact with the loader public methods like `addPsr4` for example to add some autoloading logic

Example:
`public function autoLoad(AutoLoader $loader){

		$pluginDir = plugin_dir_path( dirname( __FILE__ ) );
		$loader->addPsr4('WonderWp\\Plugin\\',array(
			$pluginDir . 'includes',
			$pluginDir . 'admin',
			$pluginDir . 'public',
		));

	}`

While this sounded interesting, it would be better to add a composer.json file at the root of the plugin. File that would be read by an autoload method, not in the plugin directly, but in its parent. This way, if the autoload routine changes, we wouldn't have to go back to our plugins and change every autoload method.

## Proposed solution 2:

Coming soon.