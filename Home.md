# webcxx
Welcome to the webcxx wiki!
## About
webcxx is a web gui library for c++ web development.

The library allows for development of websites and web applications seamlessly in pure C++.

It is designed for maximum elegance/ergonomics/simplicity.

The API is so extremely simple that you can develop at scale with ease, don't need to learn a new large API, and don't even need to know c++.

Your C++ code compiles to a .wasm and .js file with Emscripten, which then can be referenced in an html file.

It is:
- Single header only
- No external dependency
- Lightweight
- Tiny (roughly 1K LOC)
- ADL/namespace polution free

# example
```cpp
#include "webcxx.h"

// 0. instantiate your application as you would normally, however globally instead of locally
auto app = my_crazy_game_engine::create{};

auto main() -> std::int32_t {
    // 1. set styles:
    web::set_style(web::style_key::button, web::style{
        .border_thickness  = 1,
        .background_colour = web::colour_rgba{60, 60, 60, 255}
    });
    // 2. add widgets:
    web::button("my_button", "click me", []{ app.start_game(); });
    // 3. finalize:
    web::finalize();
    // 4. return:
    return 0;
]
```

# Requirements
 - LLVM/Clang + Emscripten
 - Up to date C++

# Notes:
Currently, you should use the following html code in your html file, however this will not be needed in future:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <style> html,body,#_output{display:inline-block;vertical-align:middle;width:100%;height:100%;margin:0;padding:0;border:0;}</style>
    <style>*{box-sizing:border-box;user-select:none;}</style>
</head>
<body>
    <div id="_output"></div>
    <script> console.log = value => document.getElementById('_output').innerHTML += value; </script>
    <script src="build.js"></script>
</body>
</html>
```
Build command:
```
em++ \
    main.cpp\
    -o\
    build.js\
    -s\
    NO_EXIT_RUNTIME=1\
    -sEXPORTED_RUNTIME_METHODS=[ccall,stringToNewUTF8]\
    -std=c++2c
```
and with `-sNO_DISABLE_EXCEPTION_CATCHING` if you want debug exception outputs.

To test your website/web application, you can use Emscripten's `emrun` command:
```
emrun page.html
```

# Mechanics, program flow, etc...
Upon loading your website/web application, main() will be invoked as it normally would when you execute a program.

Returning from main will pass the control back to the javascript event system.

Because of this, you will need to globally instantiate your variables used throughout the execution so their lifetime remains alive.

# Documentation
## Style
Style properties are specified via the pod `style` struct:
```cpp
web::style{
    .margin            = 5_abs,
    .padding           = 10_abs,
    .border_thickness  = 1,
    .background_colour = web::colour_rgba{60, 60, 60, 255}
}
```
Styles can be set externally and/or inline.
- External:
```cpp
web::set_style(web::style_key::button, web::style{
    .margin            = 5_abs
    .padding           = 10_abs
    .border_thickness  = 1,
    .background_colour = web::colour_rgba{60, 60, 60, 255}
});
```
- Inline:
```cpp
web::button("my_button", "click me", []{}, {}. {}, web::style{.margin = 0_abs, .padding = 0_abs});
```
___
For external styling:
- The element of which to style is specified via the `web::style_key` enum class:
```cpp
web::style_key::button;
```
- The style_key also has hovered/active/focused sub variants, which inherit from the main element style:
```cpp
web::style_key::button_hovered;
```
- The style is set via a call to `web::set_style`:
```cpp
web::set_style(style_key, style);
```
- The `web::style_key` argument to `web::set_style` is optional, and can also be either a single, or range of `web::style_keys`:
```cpp
web::set_style(style);                                            // styles all widgets
web::set_style(web::style_key::button, style);                    // styles the button widget
web::set_style({web::style_key::button, web::input_text}, style); // styles both button and text_input widgets
```
The style properties are specified as:
| category | type                    | underlying_type                  | value                                |
|----------|-------------------------|----------------------------------|--------------------------------------|
| sizing   | web::integral_absolute  | std::uintmax_t                   | 5_abs                                |
| sizing   | web::integral_relative  | std::uintmax_t                   | 5_rel                                |
| sizing   | web::calculation_string | std::string                      | "100% - 5px"_cal                     |
| colour   | web::colour_rgb         | std::std::array<std::uint8_t, 3> | web::colour_rgb{125, 125, 125, 125}; |
| colour   | web::colour_hex         | std::uintmax_t                   | web::colour_hex{0xF57F17}            |
___
## Widgets
```cpp
web::child_window("my_child_window", web::overflow_encapsulation::enabled, web::wrap_type::disabled, web::non_flex_display_type::inline_block, web::non_flex_item_justification_type::none, []{
    web::collapsing_header("my_collapsing_header", [] {
        web::button("my_button", "click me", []{ /* do something... */ });
        web::slider("my_slider", 0, 100, 50, [](std::intmax_t) { /* do something... */ });
    });
}
```
Widgets are created by simple function calls.

All widgets take in an identifier, as well as an optional label text and label size argument.

Some widgets (e.g web::button/web::slider) take in callables for callbacks (however these can also be manually set up via `web::set_callback`).

Some widgets (e.g web::window/web::collapsing_header) take in callables which define their contents.

- widgets:
  - new_line
  - text
  - link
  - image
  - image_button
  - button
  - input_text
  - input_password
  - input_number
  - slider
  - search_box
  - checkbox
  - text_box
  - dropdown
  - selection
  - list_box
  - table
  - collapsing_header
  - child_window
  - menu
  - window_splitter
