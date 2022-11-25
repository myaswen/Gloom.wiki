```
store = {
    session: {};
    notebooks: {
        all: {
            <notebookId>: {notebookData}
        },
        current: {notebookData}
    },
    pages: {
        user: {
            <pageId>: {<pageData>}
        },
        notebook: {
            <pageId>: {<pageData>}
        },
        tag: {
            <pageId>: {<pageData>}
        }
    },
    tags: {
        all: {
            <tagId>: {<tagData>}
        },
        current: {<tagData>}
    },
    tasks: {
        <taskId>: {<taskData>}
    },
    scratchpad: {<scratchpadData>}
}
```