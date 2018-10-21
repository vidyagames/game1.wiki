# CI

We use [Circle CI][circle project] to automate test runs (and eventually builds) on PRs.

## Challenges

Running headless Unity on Linux is [sort of a joke right now](https://forum.unity.com/threads/5-4-0p1-fails-to-launch-due-to-license.425277/), but someone eventually figured out [a way to make it work][unity ci guide]. I followed this guide (mostly), adapting it for Circle.  There are a couple caveats to mention:

1. The license is a personal license and it is stored as base64 encoded xml in the circle encrypted [environment variables](https://circleci.com/gh/vidyagames/game1/edit#env-vars)
2. Test reports don't currently work (see https://github.com/vidyagames/game1/issues/21)

## Making changes

Make your changes to .circleci/config.yml in the root of the repository. It's pretty straightforward

### Upgrading Unity version

The version used to build is stored in the config.yml file under 

```yaml
docker:
  - image: 
```

And should be bumped there as soon as it starts being [supported][unity docker]

[circle project]: https://circleci.com/gh/vidyagames/game1
[unity docker]: https://hub.docker.com/r/gableroux/unity3d/tags/
[unity ci guide]: https://gitlab.com/gableroux/unity3d-gitlab-ci-example/