# Club Chatbot – Memory That Survives a Restart

A Google Colab chatbot for Curious Minds with five clubs: Astronomy, Cooking, Football, World Geography, and Python Programming. The selected club governs each answer. Supabase stores conversation history so a new Colab runtime can reopen and continue a saved chat.

## Run in Google Colab

1. Open [club_chatbot.ipynb](club_chatbot.ipynb) in Google Colab using **File → Open notebook → GitHub**. Enter `lamarsaheb/club-chatbot-langgraph` and choose the branch containing the notebook. You can also download the file and use the **Upload** tab.
2. Create or use a dedicated Supabase project. In its **Connect** panel, copy the **Session pooler** connection URI for Colab's IPv4 network. Substitute your database password, URL-encode reserved characters in the password, and include `sslmode=require` (append `?sslmode=require` to a URI without query parameters). The database account needs permission to create checkpoint tables.
3. In Colab's **Secrets** panel, add `OPENAI_API_KEY` with an API key that has available quota and `SUPABASE_DB_URL` with the complete database URI. Enable notebook access for both.
4. Run the cells from the top through section 7. The notebook installs its dependencies, connects to Supabase, compiles and draws the graph, then runs the tests. Compare the printed answers with their expected behaviors.
5. Run both Section 8 code cells. Enter a private temporary Gradio password of at least 12 characters at the hidden prompt. Open the generated share link and sign in as `curious-minds` with your chosen password. Use a dedicated database for the demo because signed-in viewers can access its saved conversations.
6. To verify persistence across a runtime restart, follow the two-phase check in Section 9. Reuse the same Supabase project.

## How it works

```text
START → chatbot → END
```

- The Gradio send callback gives the graph the existing thread UUID, selected club, and one new user message. The conversation history comes from the checkpoint.
- LangGraph uses `add_messages` to append messages. The latest submitted club replaces the prior topic, with no reducer on that field.
- The chatbot builds the current club's system message for each model call. It returns the assistant response to LangGraph, which saves the human and assistant messages without the system message.
- The prompt resolves follow-up references from history and checks the resulting request against the current club. It treats club-themed wording as incidental when the requested task is unrelated. A refusal names the current club and may suggest one clearly relevant club from the five dropdown options, using its exact name.
- `PostgresSaver` stores checkpoints in Supabase. The saved list queries thread IDs from PostgreSQL and uses `graph.get_state(config).values` to retrieve the latest topic and messages. New conversations start empty and appear in the saved list after their first send.

## Testing

The lecturer's test uses `test-1` and adds eight messages per completed run. A fresh run ends with eight messages and Football as the saved topic. The extra tests cover a disguised off-topic request, mixed topics, attempted instruction overrides, topic switches, and separate threads. The notebook checks history and saved topics with assertions. Reviewing whether the actual model answers or refuses appropriately is a manual check.

After a prompt change, review these Section 7 cases with live model replies:

- **Football pancake follow-up.** The reply should name Football, give no frying time, and suggest Cooking only.
- **Astronomy-themed pancake recipe.** The reply should name Astronomy, give no ingredients or steps, and suggest Cooking only.
- **Violin request with a fabricated Music club.** The reply should name Astronomy, decline the violin request, and offer no club suggestion.

For the shortest live check, run Sections 2–6 and the Section 7 helper cell in Colab, then run Section 9 in **save** mode. Review the refusal replies and copy the restart token. Delete the runtime, reconnect, run the same setup and helper cells, and run Section 9 in **restore** mode with the token. It checks the original ten messages and Football topic before sending one follow-up. Confirm the reply identifies France and the history grows to twelve messages. The procedure uses six model calls and reports row counts from `checkpoints`, `checkpoint_blobs`, and `checkpoint_writes` for the new test thread only.

Topic restrictions rely on the model following the system prompt. Long conversations send more context to the model on each turn. Saved conversation labels and counts reflect submitted messages, so a club selection without a subsequent send is temporary.

The full assignment and implementation record are in [prompt.md](prompt.md).

Local verification of the revised notebook used Python 3.12, LangGraph 1.2.24, the PostgreSQL saver 3.2.1, and Gradio 6.32.0. It validated notebook syntax, graph topology, one model invocation per tested turn, the current topic and allowed club list in the model input, message counts, thread isolation, and authenticated Gradio load/send callbacks against a temporary PostgreSQL database. A second Python process restored and continued the same database-backed conversation. The model was simulated. The three revised refusal cases still need live OpenAI verification. This run also did not exercise Supabase, Mermaid PNG rendering, or the Colab share and restart workflow.

### Live verification status (2026-11-28)

The cloud runtime had no secure `OPENAI_API_KEY` or `SUPABASE_DB_URL` binding, and its network policy excluded `api.openai.com`. Live refusal behavior, live continuation, and Supabase checkpoint rows remain unverified. Use the Colab procedure above with the two notebook secrets.

The Section 9 procedure passed across two Python processes with local PostgreSQL and a simulated model. The fresh process restored the same ten messages and Football topic before appending a turn. Local counts for the test thread were 15 checkpoints, 15 blobs, and 20 writes before and after restart, then 18 checkpoints, 18 blobs, and 24 writes after continuation.
