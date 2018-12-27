- [ ] モデルの `dependent` の `destroy` と `delete_all` の挙動を確認する
- [ ] 保存するもののバリデーション処理はどこでするべきか考える
- [ ] service 層の create や update の処理を整理

## Cheatsheet

```ruby
create_table :books do |t|
   t.references :user
end

# or

add_reference :books, :user
```

```ruby
add_reference :books, :source, polymorphic: true, index: false
```
