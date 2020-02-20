A General Starting Set Up Of WordPress Environment to be safe for rime being.																						
									
![](https://whatminhazulasifwrite.com/wp-content/uploads/2020/02/Ethical-Hacking.jpg)
													
		*** INSTALL File Manager Plugin to edit wp-config.php																				
1. wp-config.php (https://codex.wordpress.org/Editing_wp-config.php)																						
		>> copy paste  this 11 line at the bottom of wp-config.php >> (wp-settings.php er jora line er upore boshao) [] . 																				
		(or mone rakhte - 95 no line e boshabo)																				
		===================================																				
		GO: /cPanel> File Manager > public_html > your site folder(optional) > wp-config.php > edit:																				
		define('WP_HTTP_BLOCK_EXTERNAL', false);																				
		define('FS_METHOD', 'direct');																				
		define('DISABLE_WP_CRON', true); 																				
		define('WP_MEMORY_LIMIT', '256M');																				
		define( 'WP_CACHE', true );																				
		define('WP_ALLOW_REPAIR', true);																				
		require_once(ABSPATH . 'wp-settings.php');																				
		add_filter( 'auto_update_plugin', '__return_false' ); 																				
		add_filter( 'auto_update_theme', '__return_false' ); 																				
		define( 'WP_AUTO_UPDATE_CORE', 'major' );																				
		define('WP_DEBUG', false);																				
																						
if still upload file size issue > GO: /cPanel> File Manager > public_html > your site folder > settings (top-right)> show hidden files > edit .htaccess > add >>   																						
		php_value upload_max_filesize 256M																				
																						
2. cPanel PHP Version & Options  (once in a life)		 login cpanel > go "Select PHP Version" | FOR YOUR CPANEL ONLY	Best output																			
		>> Current PHP version: 7.2 (just 1 version before - from latest one!) - set as current	">> max_execution_time -> 5000 
>> max_input_time -> 5000 
>> max_input_vars -> 5000 
>> post_max_size -> 128M 
>> upload_max_filesize -> 512M"																			
		>> Switch To PHP Options >>																				
		যেগুলোতে সংখ্যা আছে সেগুলো - click kore vitore dhuke - >  5000 likhe - apply diba  																				
		যেগুলোতে dropdown select/মেগাবাইট(M) আছে সেগুলো ম্যাক্সিমাম টা দিবা -> apply dao																				
																						
																						
																						
3. Easy Update Manager Plugin		1. easy update manager -> "INSTALL THIS PLUGIN: ""Easy Updates Manager"" - By Easy Updates Manager Team																				
																						
		Go DASHBOARD> Update Options ::: Lets Configure The Plugin: GENERAL >> CHANGE THE OPTIONS:																				
		1. Quick Config > Custom 																				
		2. WordPress Core Updates > Auto Update all minor																				
		3. Automatic Plugin Updates > choose per plugin																				
		4. Automatic Theme Updates > choose per theme																				
		5. Translation updates > disable auto update																				
																						
		Go Dashboard > Update options> Manage Update > PLUGINS																				
		>>> manually select the paid+license disabled plugins -> Bulk Options- (Plugin Update) = OFF + (Automatically Update) =OFF 																				
		>>> manually select the free plugins -> Bulk Options-  (Plugin Update) = ON + (Automatically Update) =ON																				
		Go Dashboard > Update options> Manage Update > THEMES																				
		>>> manually select the paid+nulled themes -> Bulk Options- (theme Update + Automatically Update) -> OFF 																				
		>>> manually select the free themes -> Bulk Options- (theme Update + Automatically Update) -> ON 																				
																						
																						
		Task: 04 // delete unnecessary themes & plugins & pages & posts																				
		- astra  theme (80% speedy allways (for woocommerce - ocean wp) + keep TWEENTY NINETEEN THEME as backup / delete 2016 & 2017 theme																				
		- akismet plugin delete 																				
		- all pages delete 																				
		- all posts delete 																				
																						
		Task: 05 // wps hide login plugin 																				
		*** to hide the wp login url  & add custom one : https://wordpress.org/plugins/wps-hide-login/																				
		wp dashboard > settings > wps hide login >																				
		Login url        : as i want - like:  "ma"																				
		Redirection url        : 404																				
		>> wp-admin / wp-login.php/ dashboard - these will not work & redirect  404 // no page found																				
		>> i know - word is "ma" - so login url will be: www.codemanbd.com/ma																				
																						
																						
		OPTIONAL TASKS																				
if I give you theme and plugins then you don't need to change anything. if need to change anything then																						
HOW TO DISABLE A THEME - PLUGIN VERSION UPDAYE >> google it > find - >> Stackexchange - github - pinterest - wpbiggener 		https://stackoverflow.com/questions/24123059/how-to-disable-theme-updates-on-wordpress-to-avoid-losing-my-changes																				
4_a. Theme Name & Version Change		Go: Appearance > editor > style.css	REASON: For this theme can't be checked and if checked the version - the higher version will not allow it to be updated to newer version																			
		Change theme Name: ex: Minhaz Theme																				
		Change theme version: as a higher version like: 999.6.8																				
		At below hit update to make change																				
4_b. Plugin Name & Version Change		Go: Plugins > editor:																				
		Select Premium Plugin > 																				
		Change plugin Name: ex: Minhaz plugin																				
		Change plugin version: as a higher version like: 999.6.8																				
		At below hit update to make change																				
																						
																						
																						
		Assignment - XX																				
		For any site - do "Ethical Hacking 00 Tasks																				
		=====================================																				
		>> add codes  at  wp.config - take snap																				
		>> do edit PHP versions & PHP Options - take snap																				
		>> do all configurations of : Easy Update Manager - take snap																				
		=====================================																				
		create a google doc : upload the snaps there : share the google doc(To get all view access)																				
		: submit the doc - as assignment -03 @google classroom																				
																						