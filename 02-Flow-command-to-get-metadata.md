To get the metadata, you can run the flow command `./flow prettyembed:metadata`. This command search for nodes with
the `VideoID` mixin, and tries to get the metadata. If for some reason, it is not possible to fetch the metadata
(Perhaps the video is set to private, or the ID does not exist), you will get a table with the name of the node type,
the type, the video ID and the node path.

The task comes with two options:

- `--workspace` Workspace name, default is 'live'
- `--remove` Is set, all metadata will be removed

To get an overview of the options in the cli, you can run `./flow help prettyembed:metadata`