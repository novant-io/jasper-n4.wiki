Below are the steps to compile the Jasper module jar file for `4.13` using a **self-signed certificate**.  This will allow you to build and use the module for local development and testing. 

  * In `build.gradle.kts` comment out the `id("com.tridium.niagara-signing")`
 
  * In `build.gradle.kts` comment out the `niagaraSigning` task:
 
        /*
        niagaraSigning {
         
         // load secrets
         var sec = HashMap<String, String>()
         val f = rootProject.file("secrets/signing.secrets")
         if (!f.exists()) throw Exception("ERR: signing secrets not found")
         f.forEachLine {
         if (it[0] != '#')
         sec[it.split("=")[0]] = it.split("=")[1]
         }
         
         aliases.set(listOf(sec["key_alias"]))
         signingProfileFile.set(
         project.rootProject.layout.projectDirectory.file("niagara.signing.properties")
         )
        }
        */

 
  * In `gradle.properties` comment out `gradlePluginHome`
 
  * In `gradle.properties` change `niagara_home`, `niagara_user_home`, and `org.gradle.java.installations.paths` variables to their respective current install directories
 
  * In `settings.gradle.kts` change the `gradlePluginVersion` to match the version found here (`7.3.40` in this case):

        <Niagara_Hom>\etc\m2\repository\com\tridium\niagara\com.tridium.niagara.gradle.plugin\7.3.40
 
  * In `settings.gradle.kts` change the `settingsPluginVersion` to match the version found here (`7.3.40` in this case):

        <Niagara_Home\etc\m2\repository\com\tridium\settings\multi-project\com.tridium.settings.multi-project.gradle.plugin\7.3.0