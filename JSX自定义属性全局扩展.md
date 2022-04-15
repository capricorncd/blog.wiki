Create any file with extension `.d.ts` in your project and just extend the button interface in the JSX namespace. I'm using this for creating amp pages with React.

```ts
declare namespace JSX {
    interface ExtendedButton
        extends React.DetailedHTMLProps<
            React.ButtonHTMLAttributes<HTMLButtonElement>,
            HTMLButtonElement
        > {
        customAttribute?: string;
    }

    interface IntrinsicElements {
        button: ExtendedButton;
    }
}
```

https://stackoverflow.com/questions/54869777/react-typescript-adding-custom-attribute