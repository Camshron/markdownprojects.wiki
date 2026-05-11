## 6.1 Creating a News Post

1. **Log** into SharePoint.  
2. **Select** + New
3. **Select** News Post.  
3. **Choose** Blank template.  
4. **Select** Create Post.

## 6.2 Entering Content

1. **Add** a clear title; no punctuation like : ; –  
2. **Set** author to mdsnews@iu.edu  
3. **Paste** content (format-minimized)  
4. **Disable** comments  
5. **Add** the title.
6. **Set** line spacing to 1.6.
7. **Paste** text into SharePoint from a plain text editor. Use Control-Shift-V to paste without formatting.
8. **Edit** further as needed if you did not do any editing before copying over to SharePoint.

## 6.3 Metadata / Scheduling

1. **Open** Page details  
2. **Select** relevant class years  
4. **Save & Close**
5. **Copy** URL and **Add** it to Editorial Calendar.
6. [Refer to Section 10.2.1 of the Appendix](https://github.com/Camshron/markdownprojects/wiki/10%E2%80%90Appendices#1021-sharepoint) for the required information.

## 6.4 Final Review

**Pre-Publish Checklist**
- [ ] Title & author are correct
- [ ] Content is accurate
- [ ] All links work
- [ ] Line Spacing is 1.6
- [ ] Comments are disabled
- [ ] Scheduling is correct


## 6.5 Linking to Smartsheet

1. **Copy** article URL. 
2. **Right-click** the Title/Link cell. 
3. **Click** hyperlink 
4. **Paste** URL.

## 6.6 Workflow

```mermaid
flowchart TB
ST([Start])-->S1A

  %% Section 6.1
  subgraph S1["6.1 Creating a News Post"]
    direction TD
    S1A["Log into SharePoint"]
    S1B1["Click + New"]
    S1B2["Select News Post"]
    S1C1["Open Templates panel or category"]
    S1C2["Select Blank template"]
    S1D["Click Create Post"]
  end

  %% Section 6.2
  subgraph S2["6.2 Entering Content"]
    direction TD
    S2A["Add clear title (no punctuation like : ; –)"]
    S2B["Set author to mdsnews@iu.edu"]
    S2C["Paste content (format-minimized)"]
    S2D["Disable comments"]
  end

  %% Section 6.3
  subgraph S3["6.3 Metadata / Scheduling"]
    direction TD
    S3A["Open Page details"]
    S3B["Select relevant class years"]
    S3C["Save & Close"]
    S3D["Copy URL and add to Editorial Calendar"]
  end

  %% Section 6.4
  subgraph S4["6.4 Final Review"]
    direction TD
    S4A["Check title and author"]
    S4B["Verify content accuracy"]
    S4C["Test all links"]
    S4D["Ensure comments are off"]
    S4E["Confirm scheduling is correct"]
  end

  %% Section 6.5
  subgraph S5["6.5 Linking to Smartsheet"]
    direction TD
    S5A["Copy article URL"]
    S5B["Right-click Title/Link cell"]
    S5C["Select Hyperlink"]
    S5D["Paste URL"]
  end

    S5D --> En([End])

  %% Flow connections
  S1A --> S1B1 --> S1B2 --> S1C1 --> S1C2 --> S1D --> S2A
  S2A --> S2B --> S2C --> S2D --> S3A
  S3A --> S3B --> S3C --> S3D --> S4A
  S4A --> S4B --> S4C --> S4D --> S4E --> S5A
  S5A --> S5B --> S5C --> S5D


```

```d2

direction: down

ST: Start {
  shape: oval
}

S1: 6.1 Creating a News Post {
  direction: down

  S1A: Log into SharePoint
  S1B1: Click + New
  S1B2: Select News Post
  S1C1: Open Templates panel or category
  S1C2: Select Blank template
  S1D: Click Create Post

  S1A -> S1B1 -> S1B2 -> S1C1 -> S1C2 -> S1D
}

S2: 6.2 Entering Content {
  direction: down

  S2A: Add clear title \(no punctuation like : ; –\)
  S2B: Set author to mdsnews@iu.edu
  S2C: Paste content \(format-minimized\)
  S2D: Disable comments

  S2A -> S2B -> S2C -> S2D
}

S3: 6.3 Metadata / Scheduling {
  direction: down

  S3A: Open Page details
  S3B: Select relevant class years
  S3C: Save & Close
  S3D: Copy URL and add to Editorial Calendar

  S3A -> S3B -> S3C -> S3D
}

S4: 6.4 Final Review {
  direction: down

  S4A: Check title and author
  S4B: Verify content accuracy
  S4C: Test all links
  S4D: Ensure comments are off
  S4E: Confirm scheduling is correct

  S4A -> S4B -> S4C -> S4D -> S4E
}

S5: 6.5 Linking to Smartsheet {
  direction: down

  S5A: Copy article URL
  S5B: Right-click Title/Link cell
  S5C: Select Hyperlink
  S5D: Paste URL

  S5A -> S5B -> S5C -> S5D
}

En: End {
  shape: oval
}

ST -> S1.S1A
S1.S1D -> S2.S2A
S2.S2D -> S3.S3A
S3.S3D -> S4.S4A
S4.S4E -> S5.S5A
S5.S5D -> En

```

