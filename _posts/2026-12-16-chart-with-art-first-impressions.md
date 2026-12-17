---
title: "Chart with Art: First Impressions"
description: "Epic's ambient scribe and its Memories make the prompting principles on this site easy for a busy clinician to use. What impressed me, and the Memories I use."
redirect_from:
  - /notes/2026/10/chart-with-art-coming-soon/
---

I've been charting with Art, Epic's ambient AI scribe, long enough to form an opinion: it's a clear step forward, and I think it will be far more accessible to the general practicing physician than the tools that came before it.

## Memories make good prompting the default

Other scribes I've used needed significant prompting work before the notes came out the way I wanted. Art's **Memories**, Epic's name for the standing instructions you give it, take the core lessons from the [Best Practices]({{ '/best-practices' | relative_url }}) page and make them intuitive for a busy clinician:

- **Modular.** Each Memory is a short, separate instruction, not one long template.
- **Specific.** Each one says when it applies ("for any acute illness", "if an interpreter was used") and what to write.
- **Brief, with one purpose each.** The format naturally pushes you toward two principles from this site: brevity improves quality, and one prompt, one purpose. You get the benefit without having to learn the theory first.

## A Memory I didn't write

The Memory that impressed me most is one I never wrote:

```
For preventive established pediatric visits, document anticipatory guidance discussed during the visit, including online safety/social media or 'catfishing' counseling when it is mentioned.
```

Over the past few months I've made a concerted effort to counsel families about online safety. I noticed my well child notes were capturing those conversations well. Only later did I realize Art had added a whole Memory on its own to look for them.

That is an example of the tool adapting to my needs without my having to adjust it. I expect this to keep improving its performance over time and to help it outperform its competitors. It also matters most for the physicians who don't have the bandwidth to learn the fine details of how to get the most out of these tools.

## Interpreter documentation that actually works

These two Memories work as a pair:

```
For all visits, if an interpreter was used during the visit, add a final line at the bottom of the Assessment and Plan that reads: Interpreter: ***

If the interpreter's name is provided, then please write the interpreter's name instead of the ***.
```

```
For all visits, if the conversation was conducted in Spanish and no interpreter was used, add a final line at the bottom of the Assessment and Plan that reads exactly: Spanish interpreter available and offered but declined.
```

Despite a lot of experiments, I was never able to get this to work in other tools. Art identifies whether an interpreter was used, includes their name when it's given, and uses my exact wording when the visit was in Spanish and an interpreter was declined. Working through an if/then tree like that from the subjective context of a conversation transcript is a real advance in the model's intelligence and adaptability.

## Teaching through Scribing

The scribe memory for teaching is able to successfully identify if a resident presents the case and then insert one of my teaching questions at the bottom of the Assessment and Plan.  I find this really impressive.  It is certainly an extra bell and whistle outside the my main workflow, but the fact that this works well has been something I have really enjoyed.  Since it happens automatically I have ended up using it a lot more than when I needed to trigger it by hand with Epic Text Assistant.

## The Memories I use

All of my current Memories are in the [Epic Art section of the Prompt Library]({{ '/prompt-library#platform-epic-art' | relative_url }}), ready to copy:

- Interpreter used, with name
- Spanish visit, interpreter declined
- Well child check summary paragraph
- Acute illness supportive care and return precautions
- Injury and musculoskeletal supportive care
- Dated interval updates for chronic problems
- Clinical pearl and Socratic question when teaching
- Anticipatory guidance, including online safety (the one Art wrote)

You'll notice many of them are similar to what was previously included as DAX custom instructions.  The major difference for me was that it took very little effort for Chart with Art to follow those custom instructions whereas previously it had required quite a bit of experimentation.

## Encouraging progress

Making Memories has been far more intuitive than any prompting I've done before, and it has been neat to watch this technology improve so much in such a short time. If you've held off on customizing your scribe because it seemed like too much work, Chart with Art is a great place to start.  

Previously stating that AI scribes was the future was fueled primarily by a hope for the promise of what this technology could do, but Chart with Art actually delivers on that promise.  It will take time, but the way forward for widespread adoption seems clear at this point.