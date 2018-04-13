## Available Methods

| Method | Description |
| ------ | ----------- |
| [#characters](#characters) | Fetches a list of comic characters. |
| [#character](#character) | Fetches a single character resource. |


#### characters
Fetches a list of comic characters. Can receive optional params.
```ruby
client.characters
```

#### character

Fetches a single character resource. Accepts an integer or string value as character id.

```ruby
client.character(1009610)
client.character('Spider-Man')
```