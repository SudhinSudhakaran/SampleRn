./gradlew generateCodegenArtifactsFromSchema

./gradlew clean && ./gradlew generateCodegenArtifactsFromSchema --rerun-tasks && ./gradlew bundleRelease

npx npm-check-updates -u && yarn install
