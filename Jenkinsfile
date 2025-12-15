pipeline {
  agent any

  tools {
    jdk 'OpenJDK8'
    maven 'Maven-3.6.2'
  }

  environment {
    MAVEN_SETTINGS_FILE_ID      = 'artifactory-maven-settings'
    ARTIFACTORY_CREDENTIALS_ID  = 'artifactory-jenkins'

    IS_RELEASE_BRANCH           = "${env.BRANCH_NAME?.startsWith('release/')}"
    IS_MAIN_BRANCH              = "${env.BRANCH_NAME == 'main'}"
    IS_FEATURE_BRANCH           = "${env.BRANCH_NAME?.startsWith('feature/')}"
  }

  stages {

    stage('Version Management') {
      when {
        expression { env.IS_RELEASE_BRANCH == 'true' }
      }
      steps {
        script {
          env.FULL_VERSION = determineNextVersion()
          echo "✓ Next version determined: ${env.FULL_VERSION}"
        }

        configFileProvider([
          configFile(
            fileId: "${MAVEN_SETTINGS_FILE_ID}",
            variable: 'MAVEN_SETTINGS'
          )
        ]) {
          dir('suggest-lib') {
            sh """
              mvn -s "${MAVEN_SETTINGS}" versions:set -DnewVersion=${env.FULL_VERSION} -B
            """
          }
        }
      }
    }

    stage('Compile & Test') {
      when {
        anyOf {
          expression { env.IS_RELEASE_BRANCH == 'true' }
          expression { env.IS_MAIN_BRANCH == 'true' }
          expression { env.IS_FEATURE_BRANCH == 'true' }
        }
      }
      steps {
        configFileProvider([
          configFile(
            fileId: "${MAVEN_SETTINGS_FILE_ID}",
            variable: 'MAVEN_SETTINGS'
          )
        ]) {
          dir('suggest-lib') {
            sh """
              mvn -s "${MAVEN_SETTINGS}" verify -B
            """
          }
        }
      }
    }

    stage('Publish') {
      when {
        anyOf {
          expression { env.IS_RELEASE_BRANCH == 'true' }
          expression { env.IS_MAIN_BRANCH == 'true' }
        }
      }
      steps {
        withCredentials([
          usernamePassword(
            credentialsId: ARTIFACTORY_CREDENTIALS_ID,
            usernameVariable: 'ARTIFACTORY_USERNAME',
            passwordVariable: 'ARTIFACTORY_PASSWORD'
          )
        ]) {
          configFileProvider([
            configFile(
              fileId: "${MAVEN_SETTINGS_FILE_ID}",
              variable: 'MAVEN_SETTINGS'
            )
          ]) {
            dir('suggest-lib') {
              sh """
                mvn -s "${MAVEN_SETTINGS}" deploy -DskipTests -B
              """
            }
          }
        }
      }
    }

    stage('Git Tagging') {
      when {
      
        expression { env.IS_RELEASE_BRANCH == 'true' }
      }
      steps {
        withCredentials([
          usernamePassword(
            credentialsId: 'gitlab-https',
            usernameVariable: 'GIT_USER',
            passwordVariable: 'GIT_PASSWORD'
          )
        ]) {
          sh """
            echo "[CLEANUP] Cleaning workspace..."
            git clean -fdx || true

            echo "[CHECK] git status after cleanup:"
            git status

            echo "[TAG] Configuring Git remote with credentials..."
            git config user.name "${GIT_USER}"
            git config user.email "jenkins@gitlab.com"

            git config remote.origin.url "https://${GIT_USER}:${GIT_PASSWORD}@gitlab.com/tziyon31/suggest-lib.git"

            echo "  [TAG] Creating Git tag v${env.FULL_VERSION}..."
            git tag "v${env.FULL_VERSION}"

            echo "[TAG] Pushing tag to remote..."
            git push origin "v${env.FULL_VERSION}"

            echo "✓ Tag pushed successfully: v${env.FULL_VERSION}"
          """
        }
      }
    }
  }
}

def determineNextVersion() {
    // BRANCH_NAME expected: release/1.2
    def branchName = env.BRANCH_NAME ?: ""
    if (!branchName.startsWith("release/")) {
        error "determineNextVersion called on non-release branch: ${branchName}"
    }

    // baseVersion = "1.2"
    def baseVersion = branchName.replaceFirst(/^release\//, '')
    echo "Base version from branch: ${baseVersion}"

    // Find latest tag matching v1.2.* or 1.2.*
    def latestTag = sh(
        script: "git tag -l 'v${baseVersion}.*' '${baseVersion}.*' | sed 's/^v//' | sort -V | tail -1",
        returnStdout: true
    ).trim()

    int patchVersion = 0
    if (latestTag) {
        echo "Latest tag found: ${latestTag}"
        def parts = latestTag.split('\\.')
        if (parts.length >= 3) {
            patchVersion = parts[2].toInteger() + 1
        } else {
            patchVersion = 1
        }
    } else {
        echo "No existing tags found, starting with patch 0 (first push to new release branch)"
        patchVersion = 0
    }

    def fullVersion = "${baseVersion}.${patchVersion}"
    echo "Calculated next full version: ${fullVersion}"
    return fullVersion
}
