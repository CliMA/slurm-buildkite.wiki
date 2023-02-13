You can send messages or upload images to the CliMA Slack.

# Sending messages

```
slack-message [opts...]
```
the options are:
- `-c #channelname` (to send to a channel) or `-c @personname` (to send a direct message)
  - if sending to a channel, you will first have to add the `climabot` app to the channel
- `-x message`: the text string to send

## Example

```yaml
  - command:
      - slack-message -c "#slurm-buildkite-testing" -x "hello from $$BUILDKITE_BUILD_URL"
```

# Uploading files/images
```
slack-upload [opts...]
```
the options are:
- `-c #channelname` (to send to a channel) or `-c @personname` (to send a direct message)
  - if sending to a channel, you will first have to add the `climabot` app to the channel
- `-f filename`: filename to upload
- `-t filetype`: see https://api.slack.com/types/file#file_types
- `-n title`: title of slack post
- `-x message`: comment string
