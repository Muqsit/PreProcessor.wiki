At the current stage, there are some cases where PreProcessor will convert your very valid syntax to an invalid syntax.

## The Obvious
- Avoid using `Preprocessor::export($output_folder, $overwrite = true)` (`$overwrite` is `false` by default).
- Read the output logged by PreProcessor to be aware of what changed.

## `PreProcessor::commentOut()`
### Method calls on a method that was commented out results in syntax error
```diff
- $player->getUniqueId()->toString();
+ /* $player->getUniqueId() */->toString();
```
`PHP Parse error:  syntax error, unexpected '->' (T_OBJECT_OPERATOR)`
### Method calls that were encapsed in string and commented out results in unexpected behaviour
```diff
- $player->sendMessage("{$player->getName()} says Hello!");
+ $player->sendMessage("{{/* $player->getName() */}} says Hello!");
```
`PHP Notice:  Undefined property: Player::$getName`<br>
The string gets resolved to `{{/* () */}} says Hello!`