**Using this boilerplate is pretty straight forward**
## Generator option
1. clone alias tools repo `git clone https://github.com/N-Molham/alias-tools.git`
2. `composer install`
3. add the repo directory to the system's global path. ex: [Windows](https://www.computerhope.com/issues/ch000549.htm)
4. open command line/terminal and navigate to the WP installation plugin's directory
5. run command `new-plugin`, that's it, just fill in the prompt inputs

## Manual option
1. Clone the repo `git clone https://github.com/N-Molham/wp-plugins-boilerplate.git woocomeerce-dynamic-pricing`
2. WordPress best practice is to rename the plugin's main file with the same name as plugin's directly which also the plugin's slug/domain name, ex:
   * `mv init.php woocomeerce-dynamic-pricing.php`
   * `Gruntfile.js > plugin_args.main_file`
3. Change the namespace to what you see fit in all files, ex:
   * `WP_Plugins\Boilerplate => WooCommerce_Extension\Dynamic_Pricing`
4. Change the text-domain in the header it's related constant, ex:
   * `Text Domain: wp-plugin-domain > Text Domain: woocomeerce-dynamic-pricing`
5. Replace naming prefix of `WPPB_` & `wppb_` to what you see fit and describe the plugin, ex: 
   * `WPPB_MAIN_FILE => WCDP_MAIN_FILE`
   * `do_action_ref_array( 'wppb_loaded', [ &$this ] ); => do_action_ref_array( 'wcdp_loaded', [ &$this ] );`
6. Rename plugin's main function, ex:
   * `wp_plugin_boilerplate() => woocommerce_dynamic_pricing()`

**it's optimal way I know 😄 but I am working on improving it with something more robust and maybe a small generator tool**