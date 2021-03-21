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

## Import data

### SumDU
- `rails runner 'SumduService.import_teachers'`
- `rails runner 'SumduService.import_groups'`
- `rails runner 'SumduService.import_auditoriums'`

### KHNUE
- `rails runner 'KhnueService.import_teachers'`
- `rails runner 'KhnueService.import_auditoriums'`
- `rails runner 'KhnueService.import_groups'` (*Very long !!!*)

### KPI
- `rails runner 'KpiService.import_groups'`
- `rails runner 'KpiService.import_teachers'`

Generate links, for old records (*optional*)
- `Auditorium.find_each(&:save)`
- `Group.find_each(&:save)`
- `Teacher.find_each(&:save)`
- `Building.find_each(&:save)`

Reset `updated_at` dates
- `rails runner 'Teacher.reset_update_date'`
- `rails runner 'Group.reset_update_date'`
- `rails runner 'Auditorium.reset_update_date'`