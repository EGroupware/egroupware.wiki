If something is referenced in javascript and it becomes detached from our our structures (DOM or etemplate) it can remain in memory after the popup or tab closes.  The javascript engine will garbage collect automatically, but will not clean up anything that is still referenced. 
 This consumes memory over time.  This also applies to Objects and Arrays - if it is still referenced, it can't be garbage collected.

# Avoiding Memory Leaks: Clean up after yourself
If you create an object, it has to be removed.  

* Old widget DOM nodes are usually removed automatically
* WebComponent widgets are (should be) self contained

Keeping an internal reference to a DOM node will often result in a memory leak because the reference prevents the node from being garbage collected.

### Bad: This creates a reference to a DOM node.  
Even if the node is removed, the reference remains and the node is retained in memory as a detached node.
```
loadingFinished() {
	this.specialNode = this.node.querySelector("#special");
}
```

### Better: The node is released
When the container is destroyed, the node is removed and the reference is cleared.

```
loadingFinished() {
	this.specialNode = this.node.querySelector("#special");
}
destroy() {
	this.specialNode.remove();
	this.specialNode = null;
}
```

### Current best: No reference
By using an accessor instead of a reference, we don't need `loadingFinished()` to setup or `destroy()` to clean up.
```
get specialNode() { return this.node?.querySelector("#special"); }
```

# Finding Memory Leaks
The tool to find memory leaks is the "Memory" tab in Chrome's DevTools.  Use '[Heap snapshot](https://developer.chrome.com/docs/devtools/memory-problems/heap-snapshots)'.  All the tools have their place and this is just an overview of strategy, see the docs for more information.
![Screenshot from 2025-03-19 10-36-00](https://github.com/user-attachments/assets/c19f4a42-12b0-4ee4-bda2-e11ecbe9f5ad)

The general strategy is "3 snapshots":
# First snapshot is baseline, before you do a thing.
# Do a thing and get back to baseline state. (Open & close a popup, tab or dialog, add then remove, etc.)
# Second snapshot.  
# Do it again, and back to baseline state.
# Third snapshot.

Using the Summary view, look at objects created between second and third snapshots.  This avoids capturing any first-time setup things, since we're looking for leaks.

## What are you looking for?
In general the biggest memory users have the largest "Retained Size", so that's what you would look at first.  However in EGroupware, usually the culprits of memory leaks are detached DOM nodes that got retained.  Use the 'Class filter' to search for "Detached" to show only detached DOM Nodes.  Once there are no detatched nodes, then it's time to look into the others.