# Copilot Instructions for Omincofood

## Project Overview

This is a WordPress site running the **Hello Elementor** theme (v3.4.5) with Elementor page builder. The site is served locally via Local (formerly Local by Flywheel) with a MySQL database. Architecture follows WordPress conventions with the Hello Elementor theme providing a lightweight, minimalist foundation built specifically for Elementor.

## Core Architecture

### Entry Points & Routing
- **[index.php](index.php)**: Main WordPress entry point; don't edit directly
- **[wp-config.php](wp-config.php)**: Database and environment configuration; locally configured with `DB_NAME='local'`, `DB_USER='root'`, `DB_PASSWORD='root'`
- **Theme Bootstrap**: [wp-content/themes/hello-elementor/functions.php](wp-content/themes/hello-elementor/functions.php) loads the theme via the `HelloTheme\Theme` singleton class in [theme.php](wp-content/themes/hello-elementor/theme.php)

### Theme Architecture Pattern
The Hello Elementor theme uses a **modular singleton pattern** with SPL autoloading:
- **Singleton**: `HelloTheme\Theme` class (in [theme.php](wp-content/themes/hello-elementor/theme.php)) uses the singleton pattern—instantiate only once via `Theme::instance()`
- **Autoloading**: Classes in `HelloTheme\*` namespace automatically load from [includes/](wp-content/themes/hello-elementor/includes/) directory; `HelloTheme\Includes\Settings\Settings_Header` loads from `includes/settings/settings-header.php`
- **Module Pattern**: Theme modules extend `Module_Base` (in [includes/module-base.php](wp-content/themes/hello-elementor/includes/module-base.php))

### Template Hierarchy
[index.php](wp-content/themes/hello-elementor/index.php) route requests via `get_template_part()` to [template-parts/](wp-content/themes/hello-elementor/template-parts/):
- **Singular pages/posts**: [template-parts/single.php](wp-content/themes/hello-elementor/template-parts/single.php)
- **Archives/Home**: [template-parts/archive.php](wp-content/themes/hello-elementor/template-parts/archive.php)
- **Search results**: [template-parts/search.php](wp-content/themes/hello-elementor/template-parts/search.php)
- **404 errors**: [template-parts/404.php](wp-content/themes/hello-elementor/template-parts/404.php)

**Elementor Integration**: If Elementor Premium is active, `elementor_theme_do_location()` renders Elementor-designed headers/footers, bypassing default templates.

## Critical Workflows

### Local Development Server
- **Environment**: Local (Flywheel-based) with WordPress 6.0+
- **Database**: MySQL, locally accessible at `localhost` with credentials in [wp-config.php](wp-config.php)
- **WordPress Debugging**: `WP_DEBUG` is `false` in [wp-config.php](wp-config.php); set to `true` to enable error logs
- **No build step**: This is a PHP/WordPress site—no npm/composer build required for theme changes

### Theme Customization Workflows
1. **Via Elementor**: Use Elementor page builder interface to design pages/headers/footers
2. **Via WordPress Customizer**: [includes/customizer-functions.php](wp-content/themes/hello-elementor/includes/customizer-functions.php) registers customizer options for header/footer (active in `is_customize_preview()`)
3. **Via Child Theme**: Create child theme extending hello-elementor for custom functionality; inherit theme constants/functions
4. **Via Filters**: The theme exposes multiple filters (e.g., `hello_elementor_register_menus`, `hello_elementor_add_theme_support`, `hello_elementor_enqueue_style`) to allow modification without editing core theme files

### Adding Custom Theme Features
Place custom code in a child theme's `functions.php` or custom plugin. Examples:
- **Custom Styles**: Enqueue custom CSS via `wp_enqueue_style()` using theme path constants (`HELLO_THEME_STYLE_URL`)
- **Custom Scripts**: Enqueue via `wp_enqueue_script()` with proper dependency management
- **Custom Post Types/Taxonomies**: Register in `init` hook
- **Elementor Extensions**: Hook into `elementor/init` (see [includes/elementor-functions.php](wp-content/themes/hello-elementor/includes/elementor-functions.php) pattern)

## Project-Specific Conventions

### Theme Constants
Defined in [functions.php](wp-content/themes/hello-elementor/functions.php) (lines 13-22):
- `HELLO_ELEMENTOR_VERSION`: Theme version (3.4.5)
- `HELLO_THEME_PATH`: Absolute path to theme directory
- `HELLO_THEME_STYLE_URL`: Points to [assets/css/](wp-content/themes/hello-elementor/assets/css/)
- `HELLO_THEME_SCRIPTS_URL`: Points to [assets/js/](wp-content/themes/hello-elementor/assets/js/)

Use these constants in child themes/plugins instead of hardcoding paths.

### Settings & Options
- **Kit Settings**: Stored in Elementor Kit; access via `hello_elementor_get_setting( $setting_id )` helper (cached globally in `$hello_elementor_settings`)
- **Theme Version Tracking**: `hello_theme_version` option stores installed version; updated on theme init

### Hook Points (Common Filters/Actions)
- `after_setup_theme`: Theme setup phase (add theme support, register menus)
- `wp_enqueue_scripts`: Enqueue public-facing CSS/JS
- `wp_head`: Add meta tags (see `hello_elementor_add_description_meta_tag()`)
- `elementor/init`: Elementor-specific setup (register Kit tabs, settings)
- `elementor/theme/register_locations`: Register Elementor theme locations (header, footer, single, archive)

### WooCommerce Support
Hello Elementor includes native WooCommerce support:
- Product gallery features enabled (zoom, lightbox, swipe) via theme support flags
- Can be disabled via `hello_elementor_add_woocommerce_support` filter

## Key Integration Points

### With Elementor Plugin
- **Theme Builder Integration**: Elementor Pro can override templates via `elementor_theme_do_location()`
- **Header/Footer Management**: Managed in Elementor Kit settings via `Settings_Header`/`Settings_Footer` classes (in [includes/settings/](wp-content/themes/hello-elementor/includes/settings/))
- **Dynamic Header/Footer Parts**: [template-parts/dynamic-header.php](wp-content/themes/hello-elementor/template-parts/dynamic-header.php) and [dynamic-footer.php](wp-content/themes/hello-elementor/template-parts/dynamic-footer.php) render Elementor-designed layouts when active

### Active Plugins
- **elementor/**: Elementor page builder (free)
- **elementor-pro/**: Elementor Pro (premium features)
- **header-footer-elementor/**: Additional header/footer management

## Development Best Practices

1. **Always use theme constants** for asset URLs; never hardcode paths
2. **Apply filters before implementing features**: Check for `hello_elementor_*` filters before assuming defaults
3. **Backward compatibility matters**: Theme supports alias mechanism in Theme class; maintain old class names for deprecated classes
4. **Elementor-first development**: Assume end users will design via Elementor; theme templates are fallbacks
5. **Cache settings aggressively**: Use the `hello_elementor_settings` global cache for Kit settings (avoid repeated DB queries)
6. **Use `apply_filters()`**: Allow customization via filters in child themes/plugins (see `hello_elementor_add_woocommerce_support` pattern)

## File Structure Quick Reference

- **[includes/elementor-functions.php](wp-content/themes/hello-elementor/includes/elementor-functions.php)**: Elementor integration (Kit settings, header/footer tabs)
- **[includes/customizer-functions.php](wp-content/themes/hello-elementor/includes/customizer-functions.php)**: WordPress Customizer integration
- **[includes/settings/](wp-content/themes/hello-elementor/includes/settings/)**: Elementor Kit settings UI
- **[assets/css/](wp-content/themes/hello-elementor/assets/css/)**: Theme stylesheets (reset.css, theme.css, header-footer.css)
- **[modules/](wp-content/themes/hello-elementor/modules/)**: Module components (admin-home/)
- **[template-parts/](wp-content/themes/hello-elementor/template-parts/)**: Conditional template loading
