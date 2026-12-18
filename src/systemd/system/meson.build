configure_file(input : 'wireplumber.service.in',
               output : 'wireplumber.service',
               configuration : systemd_config,
               install_dir : systemd_system_unit_dir)
configure_file(input : 'wireplumber@.service.in',
               output : 'wireplumber@.service',
               configuration : systemd_config,
               install_dir : systemd_system_unit_dir)

if get_option('systemd-system-device-activation')
  install_data(sources : 'wireplumber.service-device-activation.conf',
               rename : 'device-activation.conf',
               install_dir : systemd_system_unit_dir / 'wireplumber.service.d')
endif
