# Development

Setup database
- `rake db:setup`
- `rake db:migrate`
- `rake db:seed`

Reset increment of `id` (*optional*)
- `rails runner 'Teacher.reset_increment'`
- `rails runner 'Group.reset_increment'`
- `rails runner 'Auditorium.reset_increment'`
- `rails runner 'Record.reset_increment'`

## Create admin for **ActiveAdmin**
Launch Rails console:

`rails c`

And enter:

`AdminUser.create(email: 'your_email', password: 'your_password', role: 'admin')`

Then you can login as admin to **ActiveAdmin** (`/admin`)

## Import data

### SumDU
- `rails runner 'SumduService.import_teachers'`
- `rails runner 'SumduService.import_groups'`
- `rails runner 'SumduService.import_auditoriums'`

### KHNUE
- `rails runner 'KhnueService.import_teachers'`
- `rails runner 'KhnueService.import_auditoriums'`
- `rails runner 'KhnueService.import_groups'`

### KPI
- `rails runner 'KpiService.import_groups'`
- `rails runner 'KpiService.import_teachers'`

### NUFT
- `rails runner 'NuftService.import_groups'`
- `rails runner 'NuftService.import_teachers'`

### PNU
- `rails runner 'PnuService.import_groups'`
- `rails runner 'PnuService.import_teachers'`

### ZNAU
- `rails runner 'ZnauService.import_groups'`
- `rails runner 'ZnauService.import_teachers'`

### SSPU
- `rails runner 'SspuService.import_groups'`
- `rails runner 'SspuService.import_teachers'`

### GPNU
- `rails runner 'GpnuService.import_groups'`
- `rails runner 'GpnuService.import_teachers'`

### LNU
- `rails runner 'LnuService.import_groups'`
- `rails runner 'LnuService.import_teachers'`

### NUWM
- `rails runner 'NuwmService.import_groups'`
- `rails runner 'NuwmService.import_teachers'`

### UBS
- `rails runner 'UbsService.import_groups'`
- `rails runner 'UbsService.import_teachers'`

### LDUBGD
- `rails runner 'LdubgdService.import_groups'`
- `rails runner 'LdubgdService.import_teachers'`

### NUNG
- `rails runner 'NungService.import_groups'`
- `rails runner 'NungService.import_teachers'`

### NPU
- `rails runner 'NpuService.import_groups'`
- `rails runner 'NpuService.import_teachers'`

### KTEPC KNUTE
- `rails runner 'KtepcKnuteService.import_groups'`
- `rails runner 'KtepcKnuteService.import_teachers'`

### UGI
- `rails runner 'UgiService.import_groups'`
- `rails runner 'UgiService.import_teachers'`

### KNEU
- `rails runner 'KneuService.import_groups'`
- `rails runner 'KneuService.import_teachers'`

Generate links, for old records (*optional*)
- `Auditorium.find_each(&:save)`
- `Group.find_each(&:save)`
- `Teacher.find_each(&:save)`
- `Building.find_each(&:save)`

Reset `updated_at` dates
- `rails runner 'Teacher.reset_update_date'`
- `rails runner 'Group.reset_update_date'`
- `rails runner 'Auditorium.reset_update_date'`