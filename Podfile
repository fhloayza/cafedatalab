# CocoaPods — CafeData Lab (Flutter)
#
# Orden en Mac (cada máquina tiene su propia ruta al SDK de Flutter):
#   1) Desde la raíz del proyecto: flutter pub get
#      (regenera ios/Flutter/Generated.xcconfig con FLUTTER_ROOT correcto para Xcode)
#   2) cd ios && pod install
#
# Si copiaste el proyecto desde Windows, Generated.xcconfig puede traer rutas tipo C:\...
# Este Podfile ignora esas rutas y localiza Flutter con `flutter` en el PATH para pod install.
# Abre siempre Runner.xcworkspace (no el .xcodeproj).
#
# Mínimo soportado: iOS 15.0 (Runner, tests, pods y proyecto host se alinean en post_install).

IOS_MIN_VERSION = '15.0'

platform :ios, IOS_MIN_VERSION

# CocoaPods analytics desactivado (velocidad)
ENV['COCOAPODS_DISABLE_STATS'] = 'true'

project 'Runner', {
  'Debug' => :debug,
  'Profile' => :release,
  'Release' => :release,
}

def flutter_podhelper
  File.join('packages', 'flutter_tools', 'bin', 'podhelper')
end

def flutter_root_looks_valid?(root)
  return false if root.nil? || root.strip.empty?
  # Rutas de otra OS (p. ej. Windows) rompen File.expand_path bajo macOS.
  return false if root.match?(/\A[A-Za-z]:[\\\/]/)
  helper = File.join(root, flutter_podhelper)
  File.exist?(helper)
end

def flutter_root_from_generated
  path = File.expand_path(File.join('..', 'Flutter', 'Generated.xcconfig'), __FILE__)
  return nil unless File.exist?(path)

  File.foreach(path) do |line|
    matches = line.match(/FLUTTER_ROOT\=(.*)/)
    next unless matches
    candidate = matches[1].strip.gsub(/^"|"$/, '')
    return candidate if flutter_root_looks_valid?(candidate)
  end
  nil
end

def flutter_root_from_path_env
  raw = ENV['FLUTTER_ROOT']
  return nil if raw.nil? || raw.strip.empty?
  root = raw.strip.gsub(/^"|"$/, '')
  return root if flutter_root_looks_valid?(root)
  nil
end

# CocoaPods invoca Ruby con un PATH corto: no carga ~/.zshrc ni ~/.bash_profile.
# Buscamos el binario `flutter` en ubicaciones habituales sin depender del PATH.
def flutter_root_from_common_install_paths
  home = ENV['HOME']
  return nil if home.nil? || home.empty?

  flutter_bins = [
    File.join(home, 'flutter', 'bin', 'flutter'),
    File.join(home, 'development', 'flutter', 'bin', 'flutter'),
    File.join(home, 'Developer', 'flutter', 'bin', 'flutter'),
    '/opt/homebrew/Caskroom/flutter/latest/flutter/bin/flutter',
    '/usr/local/Caskroom/flutter/latest/flutter/bin/flutter',
  ]

  # FVM: versión por proyecto (raíz del repo = carpeta padre de ios/)
  project_root = File.expand_path('..', File.dirname(__FILE__))
  fvm_json = File.join(project_root, '.fvm', 'fvm_config.json')
  if File.exist?(fvm_json)
    begin
      require 'json'
      ver = JSON.parse(File.read(fvm_json))['flutterSdkVersion']
      flutter_bins << File.join(home, 'fvm', 'versions', ver.to_s, 'bin', 'flutter') if ver
    rescue StandardError
      # ignorar JSON inválido
    end
  end
  flutter_bins << File.join(home, 'fvm', 'default', 'bin', 'flutter')

  flutter_bins.uniq.each do |flutter_bin|
    next unless File.file?(flutter_bin) && File.executable?(flutter_bin)
    root = File.expand_path(File.join(File.dirname(flutter_bin), '..'))
    return root if flutter_root_looks_valid?(root)
  end
  nil
end

def flutter_root_from_shell_path
  home = ENV['HOME']
  extras = []
  extras << File.join(home, 'flutter', 'bin') if home
  extras << File.join(home, 'development', 'flutter', 'bin') if home
  extras << File.join(home, 'fvm', 'default', 'bin') if home
  merged = ([*extras, ENV['PATH']].compact.join(File::PATH_SEPARATOR))
  old_path = ENV['PATH']
  ENV['PATH'] = merged
  flutter_bin = nil
  begin
    # -lic: login + interactivo → carga ~/.zshrc (muchas instalaciones solo hacen export PATH ahí)
    # -lc: login → ~/.zprofile / ~/.bash_profile
    flutter_bin = nil
    [%w[/bin/zsh -lic], %w[/bin/zsh -lc], %w[/bin/zsh -ic],
     %w[/bin/bash -lic], %w[/bin/bash -lc], %w[/bin/bash -ic]].each do |sh, flag|
      next unless File.executable?(sh)
      candidate = `#{sh} #{flag} 'command -v flutter' 2>/dev/null`.strip
      next if candidate.empty? || !File.file?(candidate) || !File.executable?(candidate)
      flutter_bin = candidate
      break
    end
    if flutter_bin.nil? || flutter_bin.empty?
      flutter_bin = `command -v flutter 2>/dev/null`.strip
    end
  ensure
    ENV['PATH'] = old_path
  end
  return nil if flutter_bin.nil? || flutter_bin.empty?
  root = File.expand_path(File.join(File.dirname(flutter_bin), '..'))
  return root if flutter_root_looks_valid?(root)
  nil
end

def flutter_root
  generated_xcode_build_settings_path = File.expand_path(File.join('..', 'Flutter', 'Generated.xcconfig'), __FILE__)
  unless File.exist?(generated_xcode_build_settings_path)
    raise "#{generated_xcode_build_settings_path} must exist. If you're running pod install manually, make sure flutter pub get is executed first"
  end

  File.foreach(generated_xcode_build_settings_path) do |line|
    matches = line.match(/FLUTTER_ROOT\=(.*)/)
    return matches[1].strip if matches
  end
  raise "FLUTTER_ROOT not found in #{generated_xcode_build_settings_path}. Try deleting Generated.xcconfig, then run flutter pub get"
end

require File.expand_path(File.join('packages', 'flutter_tools', 'bin', 'podhelper'), flutter_root)

flutter_ios_podfile_setup

# Parche Swift: sign_in_with_apple 7.0.1 + Xcode 26 (Swift 6.2) puede fallar al compilar el switch
# de ASAuthorizationError.Code con CocoaPods. Sustituimos SignInWithAppleError.swift en el plugin
# enlazado por Flutter (ver aboutyou/dart_packages@9c0e9cc).
def patch_sign_in_with_apple_error_swift
  require 'fileutils'

  patch_src = File.expand_path('patch_sign_in_with_apple/SignInWithAppleError.swift', __dir__)
  return unless File.exist?(patch_src)

  project_root = File.expand_path('..', __dir__)
  patterns = [
    File.join(project_root, '.symlinks', 'plugins', 'sign_in_with_apple', '**', 'SignInWithAppleError.swift'),
    File.join(project_root, 'ios', '.symlinks', 'plugins', 'sign_in_with_apple', '**', 'SignInWithAppleError.swift'),
  ]
  matches = patterns.flat_map { |p| Dir.glob(p) }.uniq
  # Respaldo: cualquier SignInWithAppleError.swift bajo un path sign_in_with_apple (excluye nuestro parche)
  if matches.empty?
    matches = Dir.glob(File.join(project_root, '**', 'SignInWithAppleError.swift')).select do |path|
      path.include?('sign_in_with_apple') && !path.include?('patch_sign_in_with_apple')
    end
  end
  if matches.empty?
    puts '[Podfile] Parche sign_in_with_apple: no se encontró SignInWithAppleError.swift. En la raíz del proyecto ejecuta ⁠ flutter pub get ⁠ y luego ⁠ cd ios && pod install ⁠.'
    return
  end

  matches.each do |dest|
    FileUtils.cp(patch_src, dest)
    puts "[Podfile] Parche sign_in_with_apple aplicado → #{dest}"
  end
end
# Parche Swift: algunas copias de firebase_storage muestran <#code#> en mapStorageErrorCode
# (Xcode / SDK); el upstream 13.2.0 usa switch + @unknown default sin placeholders.
# Xcode puede compilar desde .symlinks O desde ios/Pods: cubrimos ambas rutas (installer.sandbox.root).
def patch_firebase_storage_plugin_swift(installer = nil)
  require 'fileutils'

  patch_src = File.expand_path('patch_firebase_storage/FLTFirebaseStoragePlugin.swift', __dir__)
  unless File.exist?(patch_src)
    puts '[Podfile] Parche firebase_storage: falta ios/patch_firebase_storage/FLTFirebaseStoragePlugin.swift en el repo.'
    return
  end

  project_root = File.expand_path('..', __dir__)
  ios_dir = __dir__

  patterns = [
    File.join(project_root, '.symlinks', 'plugins', 'firebase_storage', '**', 'FLTFirebaseStoragePlugin.swift'),
    File.join(project_root, 'ios', '.symlinks', 'plugins', 'firebase_storage', '**', 'FLTFirebaseStoragePlugin.swift'),
    File.join(ios_dir, 'Pods', '**', 'FLTFirebaseStoragePlugin.swift'),
  ]
  matches = patterns.flat_map { |p| Dir.glob(p) }.uniq

  matches.select! do |path|
    path.include?('firebase_storage') && !path.include?('patch_firebase_storage')
  end

  if installer
    pods_root = installer.sandbox.root.to_s
    Dir.glob(File.join(pods_root, '**', 'FLTFirebaseStoragePlugin.swift')).each do |path|
      next unless path.include?('firebase_storage')
      next if path.include?('patch_firebase_storage')
      matches << path
    end
  end

  matches.uniq!

  if matches.empty?
    matches = Dir.glob(File.join(project_root, '**', 'FLTFirebaseStoragePlugin.swift')).select do |path|
      path.include?('firebase_storage') && !path.include?('patch_firebase_storage')
    end
  end

  if matches.empty?
    puts '[Podfile] Parche firebase_storage: no se encontró FLTFirebaseStoragePlugin.swift. Ejecuta flutter pub get y cd ios && pod install.'
    return
  end

  matches.each do |dest|
    FileUtils.cp(patch_src, dest)
    puts "[Podfile] Parche firebase_storage aplicado → #{dest}"
  end
end

target 'Runner' do
  use_frameworks! :linkage => :static
  use_modular_headers!

  flutter_install_all_ios_pods File.dirname(File.realpath(__FILE__))
end

def enforce_ios_deployment_target(installer, version)
  # Proyecto CocoaPods (Pods.xcodeproj): todas las configuraciones
  installer.pods_project.build_configurations.each do |config|
    config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = version
  end

  # Cada target de pod (Firebase, sign_in_with_apple, etc.)
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = version
    end
  end

  # Runner, RunnerTests y demás targets del .xcodeproj de la app (evita mezclar 12/13/14 por defecto de Xcode)
  installer.aggregate_targets.each do |aggregate_target|
    aggregate_target.user_project.native_targets.each do |target|
      target.build_configurations.each do |config|
        config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = version
      end
    end
    aggregate_target.user_project.save
  end
end

post_install do |installer|
  patch_sign_in_with_apple_error_swift
  patch_firebase_storage_plugin_swift(installer)

  installer.pods_project.targets.each do |target|
    flutter_additional_ios_build_settings(target)
    target.build_configurations.each do |config|
      # Swift 6 en pods fuerza concurrencia estricta; GTMAppAuth aún falla. Swift 5 en Pods es estable.
      config.build_settings['SWIFT_VERSION'] = '5.0'
      # Firebase / RecaptchaInterop: frameworks estáticos + headers.
      config.build_settings['CLANG_ALLOW_NON_MODULAR_INCLUDES_IN_FRAMEWORK_MODULES'] = 'YES'
      # Evita error: "double-quoted include ... in framework header, expected angle-bracketed"
      # en pods como RecaptchaInterop (Firebase Auth / App Check).
      config.build_settings['CLANG_WARN_QUOTED_INCLUDE_IN_FRAMEWORK_HEADER'] = 'NO'
    end
  end

  enforce_ios_deployment_target(installer, IOS_MIN_VERSION)
end
