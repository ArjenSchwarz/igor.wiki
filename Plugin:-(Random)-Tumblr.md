The (Random) Tumblr plugin provides an image and caption randomly from a Tumblr. The Tumblrs it uses are configured in the configuration file.

Short name: tumblr

# Commands

* tumblr: When no Tumblr name is provided, it will pick an image randomly from one of the configured Tumblrs
* tumblr [tumblrname]: When a Tumblr name is provided, it will pick an image randomly from that Tumblr

# Configuration

You have to manually configure each Tumblr you wish to use. For this you need to figure out what the DOM path is for an image, and what the path is for the accompanying text. See the example for how to provide this.

* name: The name you wish to show for the Tumblr
* url: The main URL for the Tumblr
* imagesrc: The DOM path for the image
* titlesrc: The DOM path for the image description/title

```yaml
devops:
  name: DevOps Reactions
  url: "http://devopsreactions.tumblr.com"
  imagesrc: ".item img"
  titlesrc: ".post_title"
```