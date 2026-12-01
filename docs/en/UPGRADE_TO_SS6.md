# Upgrade to Silverstripe CMS 6

## Requirements

⚠️ **BREAKING CHANGE:** Silverstripe 4 and 5 are no longer supported.

- `silverstripe/framework` constraint changed from `^4.0 || ^5.0` to `^6.0`.
- Stay on the previous module release if your project still runs SS4 or SS5.

## Namespace

⚠️ **BREAKING CHANGE:** The namespace of `ShowPasswordField` had a typo (`Passsword`, three "s"). It is now corrected.

| Before | After |
|--------|-------|
| `Sunnysideup\PassswordField\Forms\ShowPasswordField` | `Sunnysideup\PasswordField\Forms\ShowPasswordField` |

Required actions:

- Update every `use` statement and fully qualified class reference to the new namespace.
- Update YAML config (Injector, `class:` values, etc.) that references the old namespace.
- Search your project for `PassswordField` (three "s") to find leftovers.

Injector example (the old docs pointed at a non-existent `Form\Fields` path, which is now fixed):

```yaml
SilverStripe\Core\Injector\Injector:
  SilverStripe\Forms\PasswordField:
    class: Sunnysideup\PasswordField\Forms\ShowPasswordField
```

**🚨 CRITICAL REVIEW REQUIRED: The diff does not change the `autoload.psr-4` mapping in `composer.json`. Check that it maps `Sunnysideup\PasswordField\` (correct spelling) to `src/`. If it still uses the misspelled namespace, the class will not autoload. Run `composer dump-autoload` after any change.**

**🚨 CRITICAL REVIEW REQUIRED: Only `ShowPasswordField.php` was changed. Check other files in `src/`, templates, and tests for references to the old misspelled namespace.**

## Other

- `.agents/` added to `.gitignore`. No action needed.
- Added `docs/en/FINAL_REVIEW.md`, an internal review note. No action needed.
