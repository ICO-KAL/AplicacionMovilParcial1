# Descarga las dependecias

# Expo:

    npx create-expo-app MiPractica

# Entrar al proyecto:

    cd MiPractica

# Instalar navegación:

    npm install @react-navigation/native
    npm install react-native-screens react-native-safe-area-context
    npm install @react-navigation/native-stack

# Si tienes errores:

    npx expo start

    (Reemplaza `Medium_Phone` por `Small_Phone` si prefieres el otro)

# En otra terminal, verificar que ADB lo detecte:

    adb devices
    Deberías ver:

    ```javascript
    List of devices attached
    emulator-5554   device
    ```

# Si sigues viendo el error "offline", reinicia ADB:

    ```powershell
    adb kill-server
    adb start-server
    adb devices
    ```

# Alternativa para Expo / React Native:

    cd ParcialReact
    npx expo start
