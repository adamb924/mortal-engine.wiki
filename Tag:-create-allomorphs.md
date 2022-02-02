It is often helpful to create allomorphs automatically. One reason to do this would be that you're pulling allomorphs out of the lexicon, and you don't want to have to manually specify each allomorph for each stem. Another reason is that multiple morphemes participate in the same process, and you don't want to have to enter in those allomorphs manually.

When working with this tag, you're going to want to be able to inspect the model, so make sure you're familiar with [how to use the command line utility to do that](https://github.com/adamb924/mortal-engine/wiki/How-to-use-the-program#--model).

# Creating allomorphs within stem tags

The snippet below is from [[examples/23-Create-Stem-Allomorphs-1.xml|https://github.com/adamb924/mortal-engine/blob/main/examples/23-Create-Stem-Allomorphs-1.xml]]. The toy alternation for this example is that [t] becomes [d] before [u].

In this example, inside the `<stem-list>` tag there is a `<create-allomorphs>` tag. But before we get into what the `<create-allomorphs>` tag does, let's consider what the model output would be if there wasn't one. If we were to remove the `<create-allomorphs>` tag and do a model dump, we would see lexical stems like the following, each with one allomorph:

```
LexicalStem(1 allomorph(s),
	Allomorph(Original, 1 form(s),
		 Use in generations: true,
		(wk-LA, sit)
		Tags: noun
		Constraints ( none )
	)
	No glosses
)
```

The purpose of the `<create-allomorphs>` tag is to create _more_ allomorphs. If we include the `<create-allomorphs>` tag from the example, we get the following output:

```
LexicalStem(2 allomorph(s),
	Allomorph(Original, 1 form(s),
		 Use in generations: true,
		(wk-LA, sit)
		Tags: noun
		Constraints (1:
			NotCondition (
				FollowingPhonologicalCondition (1: ^u (wk-LA))
			)
		)
	)
	Allomorph(Derived, 1 form(s),
		 Use in generations: true,
		(wk-LA, sid)
		Tags: noun
		Constraints (1:
			FollowingPhonologicalCondition (1: ^u (wk-LA))
		)
	)
	No glosses
)
```

We now have one “Original” allomorph and one “Derived” allomorph. The derived allomorph was added automatically by the `<create-allomorphs>` tag. The derived allomorph has the form [sid], and occurs when there is a following [u]. The original allomorph has the form [sit], and occurs when there is not a following [u]. (The result will be, you get forms like [sit] and [sidu], but not *[situ].)

This is what the `<create-allomorphs>` tag looks like:

```xml
<stem-list label="Stem">
	<filename>12-stems.xml</filename>
	<matching-tag>noun</matching-tag>
	<!-- this tag will create new allomorphs, based on the conditions below -->
	<create-allomorphs>
		<!-- in this example, there is a single case (and an implied 'otherwise' case) -->
		<case>
			<!-- 'when there is a following u' -->
			<when>
				<phonological-condition type="following">
					<match-expression lang="wk-LA">^u</match-expression>
				</phonological-condition>
			</when>
			<!-- 'then replace word-final t with d' -->
			<then>
				<replace-this>
					<form lang="wk-LA">t$</form>
				</replace-this>
				<with-this>
					<form lang="wk-LA">d</form>
				</with-this>
			</then>
		</case>
	</create-allomorphs>
</stem-list>
```

The tag is a bit verbose, but hopefully semantically meaningful. The `<create-allomorphs>` tag has at least one `<case>` tag. The `<case>` tag has `<when>` and `<then>` tags: _when_ this, _then_ do this. The `<when>` tag will contain [[constraints|Constraints on allomorphs]]. When those constraints are met, a new allomorph will be generated using the replacements in the `<then>` tag. The `<then>` tag has at least one `<replace-this>` and `<with-this>` pair. (It can have more than one as well.) This replacement will be used to generate the new allomorph.

This tag has a declarative presentation rather than a procedural one. But if you wanted to describe it procedurally, you could say, “Create a new allomorph with the constraints in `<when>`. Its forms should based on the original allomorph, but performing the replacements in `<then>`.”
