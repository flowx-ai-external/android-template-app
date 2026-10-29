## Project Setup Guide

This document outlines the necessary steps to configure the project to connect to your FLOWX.AI environment.

### Prerequisites

Ensure you have the following:
- Maven repository credentials (username and password)
- Organization ID
- Environment-specific URLs (Base URL, Image Base URL, Engine Path, Authentication URL)
- Keycloak Client ID
- The UUID of the theme to be applied (optional)
- Project and Process identifiers for starting or continuing a process
- Project and UI Flow identifiers for starting an UI Flow

### Configuration Steps

To configure the application, search the codebase for comments containing `// TODO SETUP`. These comments will guide you to the specific files and lines requiring modification.
The key configuration areas are detailed below:

1. **Maven Repository Access**

   To enable Gradle to download the FLOWX.AI SDK, you must configure your Maven repository credentials.

   - **File**: `settings.gradle.kts` (in the root project directory)
   - **Action**: Locate the `maven` block for the FLOWX.AI repository and insert your provided `username` and `password`.

    ```kotlin title="settings.gradle.kts"
    // TODO SETUP: configure your maven repository here by setting the appropriate values
    maven {
        url = uri("https://nexus-jx.dev.rd.flowx.ai/repository/flowx-maven-releases/")
        credentials {
            username = "your_username"
            password = "your_password"
        }
    }
    ```

2. **FLOWX.AI SDK Version**

    Specify the version of the FLOWX.AI Android SDK.

    - **File**: `app/build.gradle.kts`
    - **Action**: Find the line starting with `val flowxSdkVersion: String = "<FLOWX-SDK-VERSION>"` and update the version number as necessary.

    ```kotlin title="app/build.gradle.kts"
    val flowxSdkVersion: String = "<FLOWX-SDK-VERSION>" // TODO SETUP: configure the SDK version. Note: use a FLOWX platform compatible version of the SDK
    dependencies {
        // TODO SETUP: configure your integration by setting the appropriate version of the SDK
        implementation("ai.flowx.android:sdk:$flowxSdkVersion")
    }
    ```

3. **SDK configuration**

   Specify the organization id.
   
   - **File**: `app/src/main/kotlin/ai/flowx/external/android/template/app/TemplateApp.kt`
   - **Action**: Find the line starting with `override val organizationId = "your-organization-id"` and set the organization id

   ```kotlin title="app/src/main/kotlin/ai/flowx/external/android/template/app/TemplateApp.kt"
   Flowx.getInstance().init(
       config = object : Config {
           override val organizationId = "your-organization-id" // TODO SETUP: configure your organization
           // ...
       }
   )
   ```

4. **Environment configuration**

   Define the connection parameters for your specific FLOWX.AI environment.

   - **File**: `app/src/main/kotlin/ai/flowx/external/android/template/app/Env.kt`
   - **Action**: Update the constant values within the `Env` object as per the comments. Pay close attention to URL formatting requirements (e.g., presence or absence of trailing slashes or suffix path segments).

    ```kotlin title="app/src/main/kotlin/ai/flowx/external/android/template/app/Env.kt"
    // TODO SETUP: configure your environment here by setting the appropriate values
    object Env {
        // Platform data:
        const val baseUrl = "your_base_url"
        const val assetsBaseUrl = "your_image_base_url"
        const val enginePath = "your_engine_path"
    
        // Keycloak data:
        const val authBaseUrl = "your_authentication_url" // should contain the `/protocol/openid-connect` suffix as path's last segments
        const val clientId = "your_client_id"
    }
    ```

5. **Theme configuration**

   Specify the workspace and the theme to be applied during process / ui flow rendering.

   - **File**: `app/src/main/kotlin/ai/flowx/external/android/template/app/screens/DashboardScreen.kt`
   - **Action**: Locate the `Flowx.getInstance().setupTheme` method call.

       - To use a remote theme, set the `themeUuid` parameter to the corresponding UUID string
       - If `themeUuid` is left empty, the SDK will attempt to load a theme from the local `assets` folder specified by `fallbackThemeJsonFileAssetsPath`. Ensure this file (e.g., `theme/some_theme.json`) exists in `app/src/main/assets/` if you intend to use a fallback.

    ```kotlin title="app/src/main/kotlin/ai/flowx/external/android/template/app/screens/DashboardScreen.kt"
    // TODO SETUP: configure your theme here by adding the `workspaceUuid`,  the `themeUuid` and/or `fallbackThemeJsonFileAssetsPath`
    Flowx.getInstance().setupTheme(
        workspaceUuid = "your_workspace_id",
        themeUuid = "your_theme_id", // when empty, no theme will be downloaded and will fallback to the theme specified in the `fallbackThemeJsonFileAssetsPath` parameter, if any
        fallbackThemeJsonFileAssetsPath = "theme/some_theme.json", // when null, no fallback will be used
    ) {
        // ...
    }
    ```

6. **Process / UI Flow definition**

   Configure the default workspace, project and:
     - process identifiers for starting or continuing a process
     - ui flow identifier for starting an ui flow

   - **File**: `app/src/main/kotlin/ai/flowx/external/android/template/app/MainViewModel.kt`
   - **Action**: Modify the constants within the companion object.
   
       - To start a new process: Provide valid values for `PROJECT_ID` and `START_PROCESS_NAME`
       - To continue an existing process: Provide the UUID of an active process instance for `CONTINUE_PROCESS_UUID`
       - To start a new ui flow: Provide valid values for `PROJECT_ID` and `START_UI_FLOW_NAME`

    ```kotlin title="app/src/main/kotlin/ai/flowx/external/android/template/app/MainViewModel.kt"
    // TODO SETUP: configure your process / ui flow here by setting the appropriate values
    companion object {
        const val WORKSPACE_ID = "your_workspace_id"
        const val PROJECT_ID = "your_project_id"
        const val START_PROCESS_NAME = "your_process_name"
        const val CONTINUE_PROCESS_UUID = "your_process_uuid"
        const val START_UI_FLOW_NAME = "your_ui_flow_name"
    }
    ```
