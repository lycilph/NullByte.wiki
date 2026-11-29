Proposed implementation sequence
So my proposed plan is:
1. Add characterization tests for ThreadSafeConsoleTerminal.
   - Focus on observable behavior rather than implementation details.
   - Do not change behavior.
2. Extract input handling.
   - Keyboard interpretation.
   - Editing/cursor state.
   - Submission.
   - History/completion coordination.
3. Extract terminal rendering/state where the boundary is clear.
   - Separate terminal state from physical console operations.
   - Reuse the existing fullscreen/panel formatters.
4. Simplify ThreadSafeConsoleTerminal into the UI-loop/coordinator role.
   - Keep the existing channel-based synchronization model.
   - Preserve public behavior.
5. Expand/adjust tests around the new seams.
   - Move tests toward the lowest layer that owns the behavior, consistent with ARCHITECTURE.md.
6. Reassess.
   - If the resulting class is cohesive, stop.
   - If we have uncovered a genuine terminal-runtime abstraction, then consider the larger architectural decomposition.
7. Update documentation only if the resulting boundaries are architectural.
   - CODEBASE.md if the structure changes.
   - ARCHITECTURE.md if ownership/boundaries change.
   - DECISIONS.md only if we make a significant architectural choice.
This also fits the project's existing testing convention: production behavior should be tested at the lowest layer that owns it, with integration tests reserved for important boundaries.
My recommendation
I would proceed with Phase 1 first, rather than creating a feature branch and immediately extracting classes.

The absence of direct ThreadSafeConsoleTerminal tests is the biggest risk. Once we have those, we can make the refactoring substantially more confidently and determine whether the class really wants three collaborators or whether a simpler cleanup is sufficient.

If you agree with this approach, the next interaction can be the test/characterization pass only. No production refactoring yet.