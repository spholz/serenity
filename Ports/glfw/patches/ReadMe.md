# Patches for glfw on SerenityOS

## `0001-Apply-shibukawa-s-fix-of-GLFW-for-Windows.patch`

Apply shibukawa's fix of GLFW for Windows

This fix is based on shibukawa's fix:
  https://github.com/glfw/glfw/pull/658
  https://github.com/shibukawa/glfw-1/commit/d36a164423c933948661f3f17576e5a6388ff251

Some minor coding style changes are made, but not yet follow glfw's one,
and some comments doesn't follow recent changes. So further work is
needed.

Co-authored-by: Yoshiki Shibukawa <yoshiki@shibu.jp>
Co-authored-by: Takuro Ashie <ashie@clear-code.com>

## `0002-Win32-Support-IME.patch`

Win32: Support IME

This commit re-organizes 9d9af132610829f295c34ceb81b17af8b567b76f.

* Use dynamic load for Imm32.
* Generalize platform-specific features to _GLFWplatform.
* Add caret-position info to preedit-callback.
* Add cursorWidth to preeditCursor and related APIs.
* Handle UTF16 data correctly.
* Handle GCS_RESULTSTR so that committed texts are processed correctly.
* Handle WM_IME_ENDCOMPOSITION to clear preedit.
* Handle WM_IME_SETCONTEXT.
    * https://learn.microsoft.com/en-us/windows/win32/intl/wm-ime-setcontext#remarks
* Refactor code shapes and variable names.

Co-authored-by: Takuro Ashie <ashie@clear-code.com>

## `0003-Apply-shibukawa-s-fix-of-GLFW-for-MacOS.patch`

Apply shibukawa's fix of GLFW for MacOS

This fix is based on shibukawa's fix:
  https://github.com/glfw/glfw/pull/658
  https://github.com/shibukawa/glfw-1/commit/d36a164423c933948661f3f17576e5a6388ff251

Co-authored-by: Yoshiki Shibukawa <yoshiki@shibu.jp>
Co-authored-by: Takuro Ashie <ashie@clear-code.com>

## `0004-macOS-Support-IME.patch`

macOS: Support IME

This commit re-organizes 31b12b7f79a5aa8bd8f8eb1488a050ab894ca289.

* Use dynamic load for TIS functions and stop using Carbon.
* Generalize platform-specific features to _GLFWplatform.
* Add caret-position info to preedit-callback.
* Handle UTF16 data correctly.
* Implement `firstRectForCharacterRange:actualRange:` to display preedit candidate window correctly.
* Suppress _glfwInputKey during preediting.
* Ensure preedit cleared after committed.
* Fix wrong length of markedRange.
* Improve IME status APIs.
* Refactor code shapes and variable names.

Co-authored-by: Takuro Ashie <ashie@clear-code.com>
Co-authored-by: xfangfang <2553041586@qq.com>

## `0005-Apply-shibukawa-s-fix-of-GLFW-for-X11.patch`

Apply shibukawa's fix of GLFW for X11

This fix is based on shibukawa's fix:
  https://github.com/glfw/glfw/pull/658

The differences is the following.

* Remove `X_HAVE_UTF8_STRING` branching since the current logic doesn't use it
* Replace `XNDestroyCallback` for `XNPreeditAttributes` in `XCreateIC`

Co-authored-by: Yoshiki Shibukawa <yoshiki@shibu.jp>
Co-authored-by: Takuro Ashie <ashie@clear-code.com>

## `0006-X11-Support-IME.patch`

X11: Support IME

This commit re-organizes 6e7f93916b96c643ca7abe45d09f72d841ff15ed.

* Load missing XIM related function symbols.
* Generalize platform-specific features to _GLFWplatform.
* Change the defalut input style to over-the-spot style.
* Rename `decodeUTF8()` to `_glfwDecodeUTF8()` to make it as internal API.
    * It will be also needed to implment input method for Wayland.
* Refactor code shapes and variable names.

About over-the-spot style and on-the-spot style on X11:

* In over-the-spot mode, almost all APIs are disabled since applications only
  need to specify the preedit candidate window position by `glfwSetPreeditCursorPos()`.
* We can change the style by enabling `GLFW_X11_ONTHESPOT` init hint, but it
  has the following problems.
    * Status APIs don't work because status callbacks don't work.
      (at least in my ibus environment).
    * Can't specify the candidate window position.

Known problems:

* Some keys (arrow, Enter, BackSpace, ...) are passed to applications during preediting.
    * This will be fixed in PR #1972 : https://github.com/glfw/glfw/pull/1972

Co-authored-by: Takuro Ashie <ashie@clear-code.com>

## `0007-Wayland-Support-text_input_unstable_v3-and-text_inpu.patch`

Wayland: Support text_input_unstable_v3 and text_input_unstable_v1

They are wayland protocols to support input methods:
https://cgit.freedesktop.org/wayland/wayland-protocols/tree/unstable/text-input/text-input-unstable-v3.xml
https://cgit.freedesktop.org/wayland/wayland-protocols/tree/unstable/text-input/text-input-unstable-v1.xml

text_input_unstable_v3 is widely supported by major desktop environment
on GNU/Linux such as GNOME or KDE.

text_input_unstable_v1 isn't so popular but Weston which is the
reference Wayland implementation supports only it and doesn't support
text_input_unstable_v3 so that we also implement it.

## `0008-tests-Add-tests-for-IME-features.patch`

tests: Add tests for IME features

Co-authored-by: Takuro Ashie <ashie@clear-code.com>

## `0009-Apply-shibukawa-s-document-fix.patch`

Apply shibukawa's document fix

This fix is from shibukawa's fix:
  https://github.com/glfw/glfw/pull/658
  https://github.com/shibukawa/glfw-1/commit/d36a164423c933948661f3f17576e5a6388ff251

## `0010-Doc-Improve-document-about-IME-features.patch`

Doc: Improve document about IME features


## `0011-Add-credit.patch`

Add credit

new

- Daijiro Fukuda
- Ryo Ichinose (from #658)
- Yasutaka Kumei (from #658)
- xfangfang

already in the list

- Takuro Ashie
- Yoshiki Shibukawa

## `0012-Add-change-log-entries.patch`

Add change log entries


## `0013-Win32-Support-preedit-candidate-feature.patch`

Win32: Support preedit candidate feature

You can use this feature when you need to manage the drawing of
the preedit candidates on the application side.

## `0014-Don-t-link-Fontconfig.patch`

Don't link Fontconfig

Load it dynamically instead.

## `0015-WIN32-Better-support-for-IME.patch`

WIN32: Better support for IME


## `0016-Add-text-input-focus-API-plumbing.patch`

Add text input focus API plumbing

Introduce glfwSetTextInputFocus(window, focused), internal state and a
platform hook for explicit application text input focus.

Track whether the application has explicitly called the API with
textInputFocusInitialized, so existing applications keep legacy platform
behavior until they opt into explicit text input focus.

This follows the text input focus direction from the IME support
discussions in clear-code/glfw#5 and clear-code/glfw#7, without changing
platform behavior yet.

## `0017-X11-Implement-text-input-focus.patch`

X11: Implement text input focus

Map explicit text input focus to XIM input context focus with XSetICFocus
and XUnsetICFocus.

On focus out, reset preedit through the existing X11 helper before
unsetting IC focus, preserving its conservative behavior.  Native FocusIn
only restores XIC focus when text input focus has not been explicitly
disabled.

## `0018-Win32-Implement-text-input-focus-with-IMM.patch`

Win32: Implement text input focus with IMM

When explicit text input focus is inactive, keep GLFW from processing its
own WM_IME_* composition, preedit, candidate and IME status paths while
preserving normal key input.

On Win32, gating GLFW message handling is not enough to prevent native IMM
candidate UI from appearing. Temporarily associate a NULL HIMC with the
window while explicit text input focus is out, then restore the saved HIMC
when focus returns.

Cancel and clear active preedit/candidate state as focus-out cleanup. After
restoring the HIMC, reapply the preedit cursor rectangle so candidate UI
uses the latest location.

## `0019-Cocoa-Bypass-text-input-system-when-unfocused.patch`

Cocoa: Bypass text input system when unfocused

When explicit text input focus is inactive, skip interpretKeyEvents and
send plain event characters through GLFW text input instead. This
prevents routing key events through NSTextInput composition while
preserving normal key input.

Applications that never call glfwSetTextInputFocus keep the previous
interpretKeyEvents behavior.

On focus out, discard marked text through the existing NSTextInputContext
reset path. Do not use TIS input source switching for this API.

This builds on the Cocoa input method work from clear-code/glfw#7.

## `0020-Wayland-Gate-text-input-routing-on-focus.patch`

Wayland: Gate text-input routing on focus

Map explicit text input focus to text-input-v3 enable/disable and
text-input-v1 activate/deactivate.

When text input focus is inactive, avoid auto-enabling text input on
protocol enter and ignore stale text-input callbacks.  Applications
that never call glfwSetTextInputFocus keep the previous enter-time
activation behavior.

On focus out, reset local preedit state and send the available protocol
reset/disable requests.

## `0021-Add-text-input-focus-toggle-to-input_text-test.patch`

Add text input focus toggle to input_text test

Expose glfwSetTextInputFocus in the input_text test so IME and text input
focus behavior can be exercised independently.

The UI starts in compatibility mode, then shows explicit Focus In or
Focus Out after the toggle is used.

## `0022-Add-text-input-focus-changelog-entry.patch`

Add text input focus changelog entry


## `0023-Wayland-Fix-text-input-v3-preedit-cursor-offsets.patch`

Wayland: Fix text input v3 preedit cursor offsets

Convert text-input-v3 preedit cursor byte offsets to GLFW's
codepoint-based caret index before reporting preedit state.

The protocol reports cursor_begin and cursor_end as UTF-8 byte offsets,
while the GLFW preedit callback exposes caret and block sizes in
codepoint units. Keep the reported preedit block as the full preedit
string because text-input-v3 does not provide styling blocks.

Also clear the current preedit state before delivering committed text,
matching the v1 path.

## `0024-Add-support-for-SerenityOS.patch`

Add support for SerenityOS


