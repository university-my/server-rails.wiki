# Production

`git pull`

`bundle install`

Setup database
- `rake db:setup RAILS_ENV=production`
- `rake db:migrate RAILS_ENV=production`
- `rake db:seed RAILS_ENV=production`

Compile assets
`RAILS_ENV=production rails assets:precompile`

Console
`rails c -e production`

## Import data

### SumDU
- `rails runner -e production 'SumduService.import_teachers'`
- `rails runner -e production 'SumduService.import_groups'`
- `rails runner -e production 'SumduService.import_auditoriums'`

### KHNUE
- `rails runner -e production 'KhnueService.import_teachers'`
- `rails runner -e production 'KhnueService.import_auditoriums'`
- `rails runner -e production 'KhnueService.import_groups'` (*Very long !!!*)

### KPI
- `rails runner -e production 'KpiService.import_groups'`
- `rails runner -e production 'KpiService.import_teachers'`

Refresh *sitemap*
`RAILS_ENV=production rake sitemap:refresh`

Restart server
`rails restart`

Other commands
`systemctl {start|stop|restart} rails.service`

## Export disciplines to JSON

`rails runner -e production 'DisciplinesHelper.export_disciplines_to_json'`