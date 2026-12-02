> **foodaylabs fork.** Imported from pub.dev `intl_phone_number_input_perci 0.7.5` (MIT, original authors credited in LICENSE) and migrated from `package:flutter/material.dart` / `cupertino.dart` to the standalone `material_ui` / `cupertino_ui` packages (Flutter 3.50 deprecation). Used by the KOCA app until upstream publishes a migrated release. Only change on top of the published code: `dart fix --apply --code=migrate_design_widgets` on `lib/` and `test/`, plus the SDK constraint.

# Intl Phone Number Input 2

This is a fork of [natintosh/intl_phone_number_input](https://github.com/natintosh/intl_phone_number_input_perci) `v0.7.4`.

Current version fixes the problem of [iOS compiling](https://github.com/natintosh/intl_phone_number_input_perci/issues/441) due missed `PhoneNumberKit` class.