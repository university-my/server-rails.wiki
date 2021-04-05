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
- `rails runner -e production 'KhnueService.import_groups'`

### KPI
- `rails runner -e production 'KpiService.import_groups'`
- `rails runner -e production 'KpiService.import_teachers'`

### NUFT
- `rails runner -e production 'NuftService.import_groups'`
- `rails runner -e production 'NuftService.import_teachers'`

### PNU
- `rails runner -e production 'PnuService.import_groups'`
- `rails runner -e production 'PnuService.import_teachers'`

### ZNAU
- `rails runner -e production 'ZnauService.import_groups'`
- `rails runner -e production 'ZnauService.import_teachers'`

### SSPU
- `rails runner -e production 'SspuService.import_groups'`
- `rails runner -e production 'SspuService.import_teachers'`

### GPNU
- `rails runner -e production 'GpnuService.import_groups'`
- `rails runner -e production 'GpnuService.import_teachers'`

### LNU
- `rails runner -e production 'LnuService.import_groups'`
- `rails runner -e production 'LnuService.import_teachers'`

### NUWM
- `rails runner -e production 'NuwmService.import_groups'`
- `rails runner -e production 'NuwmService.import_teachers'`

### UBS
- `rails runner -e production 'UbsService.import_groups'`
- `rails runner -e production 'UbsService.import_teachers'`

### LDUBGD
- `rails runner -e production 'LdubgdService.import_groups'`
- `rails runner -e production 'LdubgdService.import_teachers'`

### NUNG
- `rails runner -e production 'NungService.import_groups'`
- `rails runner -e production 'NungService.import_teachers'`

### NPU
- `rails runner -e production 'NpuService.import_groups'`
- `rails runner -e production 'NpuService.import_teachers'`

### KTEPC KNUTE
- `rails runner -e production 'KtepcKnuteService.import_groups'`
- `rails runner -e production 'KtepcKnuteService.import_teachers'`

### UGI
- `rails runner -e production 'UgiService.import_groups'`
- `rails runner -e production 'UgiService.import_teachers'`

### KNEU
- `rails runner -e production 'KneuService.import_groups'`
- `rails runner -e production 'KneuService.import_teachers'`

Refresh *sitemap*
`RAILS_ENV=production rake sitemap:refresh`

Restart server
`rails restart`

Other commands
`systemctl {start|stop|restart} rails.service`

## Export disciplines to JSON

`rails runner -e production 'DisciplinesHelper.export_disciplines_to_json'`