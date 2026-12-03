---
name: dotnet-wpf
description: Implement, review and debug Windows Presentation Foundation applications in C# or Visual Basic .NET, targeting .NET Framework or modern .NET on Windows. Use for XAML, data binding, dependency properties, commands, resources, styles, templates, layout, Dispatcher threading and WPF tests.
---

# Windows Presentation Foundation development

## Establish the project context

- Inspect the project language, target frameworks, application entry point, XAML build actions, code-behind, resource dictionaries and existing architectural conventions.
- Preserve C# or VB.NET as appropriate. For VB.NET, account for the project RootNamespace when resolving XAML x:Class and CLR namespace mappings; do not copy C# namespace assumptions.
- Confirm framework and package compatibility before using APIs. Do not migrate classic MSBuild projects, introduce an MVVM framework or rewrite the application architecture without a concrete reason.

## XAML and resources

- Keep x:Class, partial classes, event handlers, named elements, build actions and generated InitializeComponent behavior consistent. Do not edit generated XAML compiler output.
- Choose StaticResource for stable resources and DynamicResource where runtime replacement is required. Check resource scope, dictionary merge order and pack URI resolution before duplicating resources.
- Use styles, templates and resource dictionaries for shared visuals. Preserve accessibility, keyboard focus, disabled states and high-contrast behavior when replacing a control template.
- In custom controls, use template parts and visual states as appropriate. Detach handlers from old template parts before attaching to new ones in OnApplyTemplate; templates may be reapplied.
- Prefer layout panels, appropriate Grid sizing and alignment to hardcoded positions. Account for text scaling, device-independent units and monitor DPI.

## Binding and state

- Use the existing binding architecture. Understand inherited DataContext, explicit Source, ElementName and RelativeSource before changing a binding.
- Set binding direction and update timing intentionally. Diagnose binding errors using available tracing and inspect null values, conversion failures, validation rules and collection views.
- For CLR view-model properties, raise INotifyPropertyChanged after meaningful changes. Use observable collections when collection membership changes must reach the UI; item property changes still require their own notification.
- Do not replace a bound dependency property value accidentally. Use SetCurrentValue when appropriate to preserve the existing value source; understand local values, styles, bindings, coercion and animations.
- Register dependency properties with the correct owner, type, metadata and callbacks. Avoid shared mutable default values and recursive callbacks. Use read-only dependency properties where consumers should not set the value.
- Use commands when consistent with the project, including CanExecute and its invalidation. Do not require code-behind to be eliminated merely to satisfy a pattern.

## Threading and lifetime

- WPF objects often have Dispatcher affinity. Update UI objects and UI-bound state on the correct Dispatcher; use supported Dispatcher methods and avoid blocking it.
- Await I/O, use background work for appropriate CPU-bound operations, and propagate cancellation. Avoid synchronous waits on tasks whose completion requires the UI Dispatcher.
- Handle collection changes from worker threads explicitly; do not assume ObservableCollection is thread-safe. Marshal to the UI or use a correctly synchronized, framework-supported mechanism.
- Freeze a Freezable only when it can be frozen and no future mutation is required. Do not freeze objects with active bindings or animations that prevent freezing.
- Loaded and Unloaded can occur repeatedly. Avoid accumulating event subscriptions, timers and resources; distinguish temporary visual-tree removal from permanent disposal or window closure.

## Rendering and performance

- Prefer data templates and virtualization for large item lists. Verify actual virtualization and recycling with the selected panel, grouping, scrolling and container settings.
- Avoid expensive converters, layout-affecting animations and unnecessary property notifications in hot paths. Measure before optimizing.
- Custom rendering should respect device-independent coordinates, clipping and layout. Avoid repeated heavy allocations in render callbacks; invalidate only when the rendered state changes.
- Preserve native interop ownership and lifetime when using HwndHost, HwndSource or WindowsFormsHost. Test focus and DPI behavior across hosted boundaries.

## Validation

- Build all supported targets and verify XAML compilation and resource resolution. Check the actual application on Windows for binding warnings, keyboard navigation, focus, layout, DPI and theme behavior.
- Unit-test view models and pure logic without creating windows when possible. Run UI-affine tests on STA with the owning Dispatcher and a message pump when needed. Close windows and detach handlers deterministically.
- Exercise template reapplication, repeated load/unload, binding updates, command state, cancellation and shutdown where relevant. Report untested visual or platform-specific cases; a successful build is not sufficient evidence of visual correctness.

## References

- https://learn.microsoft.com/dotnet/desktop/wpf/
- https://learn.microsoft.com/dotnet/desktop/wpf/data/
- https://learn.microsoft.com/dotnet/desktop/wpf/properties/dependency-properties-overview
- https://learn.microsoft.com/dotnet/desktop/wpf/advanced/threading-model
