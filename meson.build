project('singularity-tasks', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
add_project_arguments('-DGETTEXT_PACKAGE="singularity-tasks"', language: 'c')
subdir('po')

if get_option('legacy_vala')
  add_languages('vala', native: false)

  gtk_dep  = dependency('sit-1')
  gee_dep  = dependency('gee-0.8')
  gio_dep  = dependency('gio-2.0')
  json_dep = dependency('json-glib-1.0')
  math_dep = meson.get_compiler('c').find_library('m', required: false)
  posix_dep = meson.get_compiler('vala').find_library('posix')

  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  gnome = import('gnome')
  resources = gnome.compile_resources(
    'singularity-tasks-resources',
    'legacy/resources/dev.sinty.tasks.gresource.xml',
    source_dir: meson.current_source_dir() / 'data' / 'icons',
  )

  core_sources = files(
    'legacy/src/model.vala',
    'legacy/src/storage.vala',
    'legacy/src/ical.vala',
    'legacy/src/format.vala',
    'legacy/src/quickparse.vala',
    'legacy/src/repeat.vala',
    'legacy/src/focus.vala',
    'legacy/src/calendar_feed.vala',
    'legacy/src/transfer_metadata.vala',
  )

  executable('singularity-tasks',
    core_sources + files(
      'legacy/src/row.vala',
      'legacy/src/detail.vala',
      'legacy/src/window.vala',
      'legacy/src/tasks_bus.vala',
      'legacy/src/collab.vala',
      'legacy/src/app.vala',
      'legacy/src/agent_intents.vala',
      'legacy/src/search.vala',
      'legacy/src/online.vala',
      'legacy/src/list_transfer.vala',
    ) + [resources],
    dependencies: [gtk_dep, gee_dep, gio_dep, json_dep, math_dep, libsingularity_dep],
    install: true
  )

  shared_module('singularity-tasks-widget',
    core_sources + files('legacy/src/online_mirror.vala', 'legacy/widget/today_widget.vala', 'legacy/widget/today_rows.vala', 'legacy/card/agent_card.vala'),
    dependencies: [gtk_dep, gee_dep, gio_dep, json_dep, math_dep, libsingularity_dep],
    install: true,
    install_dir: get_option('libdir') / 'singularity' / 'widgets'
  )
  shared_module('tasks-badge',
    files('legacy/plugin/tasks_badge.vala'),
    dependencies: [gtk_dep, gee_dep, gio_dep, json_dep, libsingularity_dep, dependency('libpeas-2')],
    install: true,
    install_dir: get_option('libdir') / 'singularity' / 'plugins' / 'tasks-badge'
  )
  tasks_test = executable('tasks-test',
    core_sources + files('legacy/tests/tasks_test.vala'),
    dependencies: [gee_dep, gio_dep, json_dep, math_dep, posix_dep],
  )
  test('tasks', tasks_test, env: ['TASKS_FIXTURES=' + meson.current_source_dir() / 'legacy' / 'tests' / 'fixtures', 'TZ=Europe/Rome'])

  executable('tasks-transfer-test',
    core_sources + files('legacy/src/online.vala', 'legacy/src/list_transfer.vala', 'legacy/tests/transfer_test.vala'),
    dependencies: [gtk_dep, gee_dep, gio_dep, json_dep, math_dep, libsingularity_dep],
  )
else
  foundation_binary = get_option('foundation_binary')
  foundation_widget = get_option('foundation_widget')
  foundation_badge = get_option('foundation_badge')

  if foundation_binary == '' or foundation_widget == '' or foundation_badge == ''
    foundationc = find_program('foundationc')
  endif

  if foundation_binary == ''
    run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'singularity-tasks', check: true)
    custom_target('singularity-tasks',
      output: 'singularity-tasks',
      command: [foundationc, 'build', meson.current_source_dir() / 'singularity-tasks',
                '--backend', 'llvm', '-o', '@OUTPUT@'],
      build_always_stale: true,
      build_by_default: true,
      install: true,
      install_dir: get_option('bindir')
    )
  else
    install_data(foundation_binary,
      rename: 'singularity-tasks',
      install_mode: 'rwxr-xr-x',
      install_dir: get_option('bindir')
    )
  endif

  modules = [
    ['widget', 'libsingularity-tasks-widget.so', 'libsingularity_tasks_widget.so', foundation_widget,
      get_option('libdir') / 'singularity' / 'widgets'],
    ['plugin', 'libtasks-badge.so', 'libsingularity_tasks_badge.so', foundation_badge,
      get_option('libdir') / 'singularity' / 'plugins' / 'tasks-badge'],
  ]
  foreach module : modules
    if module[3] == ''
      run_command('foundation', 'package', 'prepare', meson.current_source_dir(), check: true)
      bundle = custom_target(module[0] + '-bundle',
        output: module[0] + '-bundle',
        command: [foundationc, 'build-library', meson.current_source_dir() / module[0],
                  '--backend', 'llvm', '--kind', 'shared', '-o', '@OUTPUT@'],
        build_always_stale: true
      )
      custom_target(module[0] + '-module',
        input: bundle,
        output: module[1],
        command: ['cp', '@INPUT@' / 'lib' / module[2], '@OUTPUT@'],
        build_by_default: true,
        install: true,
        install_dir: module[4]
      )
    else
      install_data(module[3],
        rename: module[1],
        install_mode: 'rwxr-xr-x',
        install_dir: module[4]
      )
    endif
  endforeach

  install_data('resources/style.css',
    install_dir: get_option('datadir') / 'singularity-tasks'
  )
  install_data('data/icons/symbolic/tasks-priority-symbolic.svg', 'data/icons/symbolic/tasks-tag-symbolic.svg',
    install_dir: get_option('datadir') / 'singularity-tasks' / 'icons' / 'hicolor' / 'scalable' / 'actions'
  )
endif

install_data('widget/dev.sinty.tasks.today.widget',
  install_dir: get_option('datadir') / 'singularity' / 'widgets'
)

install_data('card/dev.sinty.tasks.card',
  install_dir: get_option('datadir') / 'singularity' / 'cards'
)

install_data('plugin/tasks-badge.plugin',
  install_dir: get_option('libdir') / 'singularity' / 'plugins' / 'tasks-badge'
)

install_data('data/search-providers/dev.sinty.tasks.ini',
  install_dir: get_option('datadir') / 'singularity' / 'search-providers'
)

service_conf = configuration_data()
service_conf.set('bindir', get_option('prefix') / get_option('bindir'))
configure_file(
  input: 'data/dev.sinty.tasks.service.in',
  output: 'dev.sinty.tasks.service',
  configuration: service_conf,
  install: true,
  install_dir: get_option('datadir') / 'dbus-1' / 'services'
)

install_data('data/dev.sinty.tasks.desktop',
  install_dir: get_option('datadir') / 'applications'
)

install_data('data/dev.sinty.tasks.reminders.desktop',
  install_dir: get_option('sysconfdir') / 'xdg' / 'autostart'
)

install_data('data/dev.sinty.tasks.gschema.xml',
  install_dir: get_option('datadir') / 'glib-2.0' / 'schemas'
)

install_data('data/dev.sinty.tasks.json',
  install_dir: get_option('datadir') / 'singularity' / 'app-settings'
)

install_data('data/icons/dev.sinty.tasks.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

iride = find_program('iride', required: get_option('iride'))
if iride.found()
  custom_target('iride-icon',
    input: 'data/icons/iride/iride.json',
    output: 'dev.sinty.tasks.iride',
    depend_files: files(
      'data/icons/iride/layers/000.svg',
      'data/icons/iride/layers/001.svg',
      'data/icons/iride/layers/002.svg',
      'data/icons/iride/layers/003.svg',
      'data/icons/iride/layers/004.svg',
      'data/icons/iride/layers/005.svg',
      'data/icons/iride/layers/006.svg',
      'data/icons/iride/layers/007.svg',
      'data/icons/iride/layers/008.svg',
      'data/icons/iride/layers/009.svg',
      'data/icons/iride/layers/010.svg',
      'data/icons/iride/layers/011.svg',
      'data/icons/iride/layers/012.svg',
      'data/icons/iride/layers/013.svg',
      'data/icons/iride/layers/014.svg',
      'data/icons/iride/layers/015.svg',
    ),
    command: [iride, 'build', meson.current_source_dir() / 'data' / 'icons' / 'iride', '@OUTPUT@'],
    install: true,
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
  )
endif

install_data('data/capabilities/dev.sinty.Tasks1.ini',
  install_dir: get_option('datadir') / 'singularity' / 'capabilities'
)

install_data('data/share-targets/dev.sinty.tasks.add.ini',
  install_dir: get_option('datadir') / 'singularity' / 'share-targets'
)

install_data('data/capabilities/dev.sinty.Collab.Task1.ini', 'data/capabilities/dev.sinty.Collab.TaskList1.ini',
  install_dir: get_option('datadir') / 'singularity' / 'capabilities')

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)
