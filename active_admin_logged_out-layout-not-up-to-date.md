issue [#16](https://github.com/cle61/arctic_admin/issues/16)

Check the version of activeadmin installed in your project.
If you use it from github, use the branch `2-0-alpha` for arctic_admin like this :

```ruby
  gem 'arctic_admin', github: 'activeadmin/activeadmin', branch: '2-0-alpha'
```

but it's better to use activeadmin like this (to get stable version) :

```ruby
gem 'activeadmin'
```

The activeadmin team changed many time the file : 

`app/view/layouts/active_admin_logged_out.html.erb`

if my file is not updated, make a pull request on the branch `2-0-alpha` with the new version but don't forget to add this line in the `<head>` section :

```html
<meta name='viewport' content='width=device-width, initial-scale=1'>
```